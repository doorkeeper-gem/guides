# Client ID Metadata Documents

A client, such as an MCP client, can use the HTTPS URL of a JSON document as its `client_id`. When the client starts an authorization request, Doorkeeper reads the document to learn its name, redirect URIs, scopes, and authentication method. You can accept these clients without creating each [application](../concepts/application.md) in advance.

Doorkeeper 6.0 supports [OAuth Client ID Metadata Documents](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-03) with **Active Record only**. This feature is disabled by default. The specification is still an IETF draft. The examples below follow Doorkeeper's `main` branch.

## Setup

Start with a working [Rails provider](../ruby-on-rails/getting-started.md). Generate the migrations for any columns you don't already have, then apply them before enabling the feature.

```bash
bundle exec rails generate doorkeeper:client_id_metadata_documents
bundle exec rails generate doorkeeper:pkce
bundle exec rails db:migrate
```

The first migration adds `client_id_metadata_materialized_at` to `oauth_applications`. The second adds `code_challenge` and `code_challenge_method` to `oauth_access_grants`.

In `config/initializers/doorkeeper.rb`, add the following settings to your existing configuration. This example accepts one public client and limits it to the `read` scope.

{% tabs %}
{% tab title="config/initializers/doorkeeper.rb" %}
```ruby
Doorkeeper.configure do
  issuer "https://auth.example.com"
  default_scopes :read

  use_client_id_metadata_documents scopes: %w[read]
  allow_client_id_metadata_document do |client_id|
    client_id == "https://client.example.com/oauth/client.json"
  end
end
```
{% endtab %}
{% endtabs %}

Set `issuer` explicitly so authorization responses include `iss`. Clients can discover support by checking for `"client_id_metadata_document_supported": true` in the [authorization server metadata](../ruby-on-rails/grant-flows.md#authorization-server-metadata-rfc-8414) at `/.well-known/oauth-authorization-server`.

{% hint style="warning" %}
Without an `allow_client_id_metadata_document` block, any eligible URL can become a client. Doorkeeper checks the block before fetching. To allow an entire host, compare `URI(client_id).host` with the exact hostname. A URL prefix check can also match unrelated hosts. If you enable `validate_client_before_resource_owner_authentication`, Doorkeeper can fetch documents and create application records before anyone signs in.
{% endhint %}

## Publish the client document

Serve this JSON at `https://client.example.com/oauth/client.json` with HTTP 200 and `Content-Type: application/json`. Replace the example URLs consistently on the client and server.

```json
{
  "client_id": "https://client.example.com/oauth/client.json",
  "client_name": "Calendar",
  "redirect_uris": ["https://client.example.com/callback"],
  "scope": "read",
  "token_endpoint_auth_method": "none"
}
```

- The `client_id` must exactly match the document URL, including any query string. Use an HTTPS URL of at most 255 characters with a path beyond `/`, no user information, fragment, or dot segments. The server's own issuer URL is excluded.
- Provide a nonempty array of redirect URI strings. Doorkeeper keeps the entries that pass its redirect checks and refuses the client if none remain. Out-of-band redirects are always excluded.
- If supplied, `grant_types` must include `authorization_code` and `response_types` must include `code`. Both fields are arrays.
- Use a space-separated string for `scope`. Doorkeeper keeps the intersection with the configured `scopes:` limit. A missing or blank scope gets the full limit. Without a limit, Doorkeeper uses the document's scopes or, if absent, the server's default scopes. An empty result fails discovery. Normal [scope checks](scopes.md) still apply to the authorization request.

## Behavior

### Request an authorization code

Use the [authorization code flow](../ruby-on-rails/grant-flows.md#authorization-code) with [S256 PKCE](../ruby-on-rails/pkce-flow.md). Keep `authorization_code` and `S256` enabled. Doorkeeper requires S256 for these clients even when `force_pkce` is off, and shows the consent screen even if [`skip_authorization`](skip-authorization.md) would normally apply or a matching token exists.

1. Generate a fresh verifier, its S256 challenge, and a random `state`. Direct the browser to `/oauth/authorize` with `response_type=code`, the document URL as `client_id`, the listed `redirect_uri`, `scope=read`, `state`, `code_challenge`, and `code_challenge_method=S256`. URL-encode each parameter value.
2. Check the returned `state` and `iss` against the expected values. POST a form to `/oauth/token` with `grant_type=authorization_code`, the returned `code`, the same `client_id` and `redirect_uri`, and the original `code_verifier`. The public client above sends no secret.
3. If the server issues a [refresh token](../ruby-on-rails/grant-flows.md#refresh-token), the client can use it to refresh the grant. It cannot start a client credentials, password, or implicit flow.

## Client authentication

The default method is `none` for a document that omits both authentication fields. Keep `none` in `client_authentication` for public clients. Doorkeeper rejects shared-secret methods, fields beginning with `client_secret`, and documents containing both `jwks` and `jwks_uri`.

To accept signed client assertions, install `jwt` (>= 2.7), add a nullable string column named `jwks_uri` to `oauth_applications` yourself, and enable [private_key_jwt](../ruby-on-rails/grant-flows.md#private_key_jwt) in the initializer.

```ruby
client_authentication %i[client_secret_basic client_secret_post none private_key_jwt]
```

The client declares `"token_endpoint_auth_method": "private_key_jwt"` and publishes an HTTPS `jwks_uri`. With this setup, Doorkeeper treats the client as confidential and requires a signed assertion on exchange and refresh, even if `token_endpoint_auth_methods_supported` lists both `none` and `private_key_jwt`. PKCE and any configured `public_client_access_token_expires_in` limit still apply.

## Native clients and loopback redirects

On Doorkeeper's `main` branch, you can allow HTTP loopback callbacks for native clients while keeping HTTPS enforcement for other web callbacks. Add this option to your initializer.

```ruby
Doorkeeper.configure do
  allow_http_loopback_redirect_uris true
end
```

This applies to registered and discovered clients. It permits HTTP callbacks on `127.0.0.0/8`, `[::1]`, and `localhost` before checking `force_ssl_in_redirect_uri`. The metadata document itself must still be served over HTTPS from a public address.

## Consent screen

The default consent screen shows `client.example.com: Calendar` for the example above. Without `client_name`, it shows the host alone. Anyone can choose a client name. If you [override the authorization view](../ruby-on-rails/customizing-views.md), keep the host visible by displaying the full application name.

## Fetching and rate limiting

A pre-registered application with the same UID takes precedence. Otherwise, Doorkeeper stores the URL as the application's UID and marks the first import with `client_id_metadata_materialized_at`. Later authorization requests can update the record. Successful document lookups are cached for 60 seconds per process.

If authorization fails with `invalid_client`, check the Rails log for the refusal reason. Serve the document directly from a publicly reachable host. Doorkeeper rejects redirects, private and loopback addresses, and bodies larger than 5 KiB. Failed fetches are not cached. Consider rate limiting the authorization endpoint in your application.

After a cache miss, a failed fetch blocks new authorizations even when a record exists. Existing tokens and refresh requests can still work during an outage.

Disabling the feature or removing a client from the allowlist blocks new authorizations, code exchanges, and refreshes for that client. Already issued access tokens remain usable until they expire or are [revoked](token-revocation.md).

## See also

- [PKCE Flow](../ruby-on-rails/pkce-flow.md)
- [Grant Flows](../ruby-on-rails/grant-flows.md)
- [Customizing Views](../ruby-on-rails/customizing-views.md)
- [Other Configurations](other-configurations.md)

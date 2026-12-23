# Database Design

## oauth_applications

| Field | Purpose |
| :--- | :--- |
| **id** | Primary key, in case of using RDBMs |
| **name** | Application name |
| **uid** | Unique ID, used as [_client identifier_](https://tools.ietf.org/html/rfc6749#section-2.2) |
| **secret** | Used together with `uid` for client authentication |
| **redirect_uri** | Redirects the resource owner to this URI \([spec](https://tools.ietf.org/html/rfc6749#section-3.1.2)\) |
| **scopes** | Defines which [scopes](../configuration/scopes.md) the application uses |
| **confidential** | Whether the client is confidential or public |
| **client_id_metadata_materialized_at** | Optional timestamp of the first import from a [client metadata document](../configuration/client-id-metadata-documents.md). Empty for pre-registered applications. |
| **created_at** | Creation date & time |
| **updated_at** | Date & time of latest update |

If you set `enable_application_owner` configuration option then applications table also includes:

| Field | Purpose |
| :--- | :--- |
| **owner_id** | PK of the Resource owner record |
| **owner_type** | Resource owner model name |

## oauth_access_tokens

| Field | Purpose |
| :--- | :--- |
| **id** | Primary key, in case of using RDBMs |
| **resource_owner_id** | PK of the resource owner record |
| **application_id** | PK of the client token was issued for |
| **token** | Token value |
| **refresh_token** | Refresh token value (used to refresh a token) |
| **expires_in** | TTL of the token (in seconds) |
| **revoked_at** | Date & time when token was revoked |
| **created_at** | Creation date & time |
| **scopes** | Access token scopes |
| **previous_refresh_token**| Optional column, created by the install migration. Holds the refresh token that was consumed to issue this token; it allows a retry during the transition period. Drop the column to revoke refresh tokens immediately instead — see [Refresh Token Rotation](../ruby-on-rails/grant-flows.md#refresh-token-rotation) |

If you enabled `use_polymorphic_resource_owner` configuration option then your database must
have additional columns:

| Field | Purpose |
| :--- | :--- |
| **resource_owner_type** | Resource owner model name |

## oauth_access_grants

| Field | Purpose |
| :--- | :--- |
| **id** | Primary key, in case of using RDBMs |
| **resource_owner_id** | PK of the resource owner record |
| **application_id** | PK of the client token was issued for |
| **token** | Token value |
| **expires_in** | TTL of the token (in seconds) |
| **redirect_uri** | Redirect URI |
| **revoked_at** | Date & time when token was revoked |
| **created_at** | Creation date & time |
| **scopes** | Access token scopes |

In case you enabled PKCE flow, your access grants table will include:

| Field | Purpose |
| :--- | :--- |
| **code_challenge** | Code challenge value |
| **code_challenge_method** | Code challenge method name |

## Index recommendations

Doorkeeper's default migration template creates the following indexes. If you
maintain a manual schema, ensure these are present. See the [migration template on main](https://github.com/doorkeeper-gem/doorkeeper/blob/main/lib/generators/doorkeeper/templates/migration.rb.erb).

**oauth_applications**

| Index | Type | Notes |
| :--- | :--- | :--- |
| `uid` | unique | Required for client lookup by UID |

**oauth_access_grants**

| Index | Type | Notes |
| :--- | :--- | :--- |
| `token` | unique | Authorization code lookup |
| `application_id` | non-unique | Lookup by application |
| `access_token_id` | non-unique | Access token linked to the grant for revocation on code reuse |
| `resource_owner_id` | non-unique | Lookup by resource owner |

**oauth_access_tokens**

| Index | Type | Notes |
| :--- | :--- | :--- |
| `token` | unique | Primary token lookup |
| `previous_refresh_token, created_at` | non-unique | Find replacements during refresh token rotation |
| `refresh_token` | unique | Refresh token lookup; on SQL Server this is a filtered unique index (`WHERE refresh_token IS NOT NULL`) |
| `application_id` | non-unique | Lookup by application |
| `resource_owner_id` | B-tree | Created automatically via `t.references :resource_owner, index: true` |

## Token hashing storage columns

When `hash_token_secrets` or `hash_application_secrets` is enabled, hashed
values are stored **in the same columns** — no additional database columns are
required. The plaintext value is never persisted.

| Configuration option | Affected column(s) | Strategy |
| :--- | :--- | :--- |
| `hash_token_secrets` | `oauth_access_tokens.token`, `oauth_access_grants.token`, `oauth_access_tokens.refresh_token` | Sha256Hash |
| `hash_application_secrets` | `oauth_applications.secret` | Sha256Hash or BCrypt |

The default storage strategy without hashing is plain text. When enabling hashing, you can explicitly configure `fallback: :plain` to migrate existing values on lookup.
Strategies are configured via `Doorkeeper.configure`:

```ruby
Doorkeeper.configure do
  hash_token_secrets
  hash_application_secrets using: '::Doorkeeper::SecretStoring::BCrypt'
end
```

See [Token and Application Secrets](../security/token-and-application-secrets.md)
for detailed configuration and security considerations.

## Migration notes

Check your schema before generating migrations. Some columns may already be present in a new installation.

| Migration template | Table | Columns added | Doorkeeper version |
| :--- | :--- | :--- | :--- |
| `enable_pkce_migration.rb.erb` | `oauth_access_grants` | `code_challenge` (string), `code_challenge_method` (string) | 5.0.0 |
| `add_owner_to_application_migration.rb.erb` | `oauth_applications` | `owner_id` (bigint), `owner_type` (string) | 5.0.1 |
| `enable_polymorphic_resource_owner_migration.rb.erb` | `oauth_access_tokens`, `oauth_access_grants` | `resource_owner_type` (string) | 5.4.0 |
| `add_previous_refresh_token_to_access_tokens.rb.erb` | `oauth_access_tokens` | `previous_refresh_token` (string, null: false, default: "") | 5.4.0 |
| `add_confidential_to_applications.rb.erb` | `oauth_applications` | `confidential` (boolean, null: false, default: true) | 5.0.0 |
| `remove_applications_secret_not_null_constraint.rb.erb` | `oauth_applications` | Removes `NOT NULL` from `secret` | 5.8.0 |
| `add_client_id_metadata_materialized_at_to_applications_migration.rb.erb` | `oauth_applications` | `client_id_metadata_materialized_at` (datetime) | 6.0 |
| `enable_resource_indicators_migration.rb.erb` | `oauth_access_tokens`, `oauth_access_grants` | `resource` (text) | 6.0 |
| `add_refresh_token_revoked_at_to_access_tokens.rb.erb` | `oauth_access_tokens` | `refresh_token_revoked_at` (datetime) | 6.0 |
| `add_refresh_token_scopes_to_access_tokens.rb.erb` | `oauth_access_tokens` | `refresh_token_scopes` (string) | 6.0 |

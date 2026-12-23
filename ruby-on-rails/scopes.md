# Scopes

For this guide let's create two scopes: `read` and `write`. Applications authorized with the `read` scope will be able to read public data from our API. The `write` scope will let applications change data in our API.

Go to doorkeeper's initializer and add:

{% tabs %}
{% tab title="config/initializers/doorkeeper.rb" %}
```ruby
Doorkeeper.configure do
  default_scopes :read
  optional_scopes :write
    
  enforce_configured_scopes
end
```
{% endtab %}
{% endtabs %}

`enforce_configured_scopes` validates application scopes against the configured default and optional scopes when an application is saved.

On Doorkeeper’s `main` branch, an authorization request that omits `scope` fails with `invalid_scope` if no default scopes are configured. With the example above, omitting `scope` requests `read`.


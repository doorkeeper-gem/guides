# Rake

If you are using `rake`, you can load rake tasks provided by this gem, by adding
the following line to your `Rakefile`:

```ruby
Doorkeeper::Rake.load_tasks
```

## Cleaning up the database

By default Doorkeeper is retaining expired and revoked access tokens and grants.
This allows to keep an audit log of those records, but it also leads to the
corresponding tables to grow large over the lifetime of your application.

If you are concerned about those tables growing too large,
you can regularly run the following rake task to remove stale entries
from the database:

```rake
rake doorkeeper:db:cleanup
```

With Active Record on Doorkeeper 6.0, `doorkeeper:db:cleanup` runs both revocation and expiry cleanup.

- **Revocation cleanup** deletes revoked tokens and grants even when `expires_in` is null.
- **Expiry cleanup** skips records with a null `expires_in` and preserves access token rows with a usable refresh token.

For expiry cleanup, the configured token or grant lifetime sets a minimum age. On supported databases, Doorkeeper also checks each record's own expiration time. If the configured lifetime is `nil`, only the per-record check applies. Adapters without expiration arithmetic warn and skip expiry cleanup when there is no configured lifetime.

You can also run the tasks individually.

```rake
rake doorkeeper:db:cleanup:revoked_tokens
rake doorkeeper:db:cleanup:expired_tokens
rake doorkeeper:db:cleanup:revoked_grants
rake doorkeeper:db:cleanup:expired_grants
```

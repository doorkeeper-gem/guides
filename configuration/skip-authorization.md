---
description: How to use `skip_authorization` configuration option
---

# Skip Authorization

Users using the Authorization Code Flow will see this screen after logging in:

![](../.gitbook/assets/oauth-authorization-required-2019-03-21-20-22-14.png)

Under some circumstances, you might want to let users skip the screen above and have [applications](../concepts/application.md) auto-approved \(for example, when dealing with a trusted application\).

The `skip_authorization` block returns a boolean. Doorkeeper ignores this block for clients discovered through [Client ID Metadata Documents](client-id-metadata-documents.md).

{% tabs %}
{% tab title="config/initializers/doorkeeper.rb" %}
```ruby
skip_authorization do
  true
end
```
{% endtab %}
{% endtabs %}

If you need more control over which application or user can skip the authorization, the resource owner and client will be available as block arguments:

{% tabs %}
{% tab title="config/initializers/doorkeeper.rb" %}
```ruby
skip_authorization do |resource_owner, client|
  client.superapp? || resource_owner.admin?
end
```
{% endtab %}
{% endtabs %}


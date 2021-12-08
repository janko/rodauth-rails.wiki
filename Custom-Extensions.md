When developing custom extensions for Rodauth inside your Rails project, it's
probably better to use plain modules, at least in the beginning, as Rodauth
feature design doesn't yet work well with Zeitwerk reloading.

Here is an example of an LDAP authentication extension that uses the
[simple_ldap_authenticator] gem.

```rb
# app/misc/rodauth_ldap.rb
module RodauthLdap
  def require_bcrypt?
    false
  end

  def password_match?(password)
    SimpleLdapAuthenticator.valid?(account[:email], password)
  end
end
```
```rb
# app/misc/rodauth_main.rb
class RodauthMain < Rodauth::Rails::Auth
  include RodauthLdap
  # ...
end
```

[simple_ldap_authenticator]: https://github.com/jeremyevans/simple_ldap_authenticator
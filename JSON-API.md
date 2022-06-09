## JSON (cookie-based)

To make Rodauth endpoints accessible via JSON API, enable the [`json`][json]
feature:

```rb
# app/misc/rodauth_main.rb
class RodauthMain < Rodauth::Rails::Auth
  configure do
    # ...
    enable :json
    only_json? true # accept only JSON requests (optional)
    # ...
  end
end
```

This will store account session data into the Rails session. If you're using
Rails in API-only mode, make sure to enable session store in Rails configuration:

```rb
# config/application.rb
module MyApp
  class Application < Rails::Application
    # ...
    config.session_store :cookie_store, key: '_your_app_api_session'
    config.middleware.use ActionDispatch::Cookies
    config.middleware.use config.session_store, config.session_options
    # ...
  end
end
```

## JWT (token-based)

If you rather want stateless token-based authentication via the `Authorization` header,
enable the [`jwt`][jwt] feature (which builds on top of the `json` feature) and add the
[JWT gem] to the Gemfile:

```sh
$ bundle add jwt
```
```rb
# app/misc/rodauth_main.rb
class RodauthMain < Rodauth::Rails::Auth
  configure do
    # ...
    enable :jwt
    jwt_secret "<YOUR_SECRET_KEY>" # store the JWT secret in a safe place
    only_json? true # accept only JSON requests (optional)
    # ...
  end
end
```

The JWT token will be returned after each request to Rodauth routes. To also
return the JWT token on requests to your app's routes, you can add the
following code to your base controller:

```rb
class ApplicationController < ActionController::Base
  # ...
  after_action :set_jwt_token

  private

  def set_jwt_token
    if rodauth.use_jwt? && rodauth.valid_jwt?
      response.headers["Authorization"] = rodauth.session_jwt
    end
  end
  # ...
end
```

[json]: http://rodauth.jeremyevans.net/rdoc/files/doc/json_rdoc.html
[jwt]: https://rodauth.jeremyevans.net/rdoc/files/doc/jwt_rdoc.html
[JWT gem]: https://github.com/jwt/ruby-jwt
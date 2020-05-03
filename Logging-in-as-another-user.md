Sometimes you might want to log in as another user without knowing the password, either in development to avoid having to login every time, or in production when debugging an issue of a specific user.

Doing this requires the following two Rodauth calls:

```rb
rodauth.account_from_login(account_email) # load the account with given email
rodauth.login_session("password")         # update the session with loaded account
```

One way to implement this could be to handle a special query parameter:

```rb
class ApplicationController < ActionController::Base
  before_action :check_masquerade

  private

  def check_masquerade
    if params[:masquerade] && rodauth.authenticated?
      # authorize that the authenticated user can do this (via Pundit, CanCanCan etc.)
      authorize current_account, :masquerade?

      account = Account.find(params[:masquerade])

      rodauth.account_from_login(account.email)
      rodauth.login_session("password")
    end
  end
end
```

With the above setup, given you're authenticated and have correct permissions, you can then log in as another user by visiting a page with a `masquerade` query parameter which holds the ID of the user account, e.g. `http://myapp.com/dashboard?masquerade=123`.
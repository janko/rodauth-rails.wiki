While Rodauth doesn't yet come with [OmniAuth] integration, we can build one
ourselves using the existing Rodauth API.

Let's assume we're building Facebook login. We'll start by installing the
necessary gems, and loading the Facebook OmniAuth strategy:

```rb
# Gemfile
gem "omniauth", "~> 2.0"
gem "omniauth-rails_csrf_protection" # https://github.com/omniauth/omniauth/wiki/Resolving-CVE-2015-9284
gem "omniauth-facebook"
```
```rb
# config/initializers/omniauth.rb
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :facebook, ENV["FACEBOOK_APP_ID"], ENV["FACEBOOK_APP_SECRET"],
    scope: "email", callback_path: "/auth/facebook/callback"
end
```

Since users might potentially want to login with multiple external providers, let's
create an `account_identities` table that will have a many-to-one relationship
with the `accounts` table:

```sh
$ rails generate model AccountIdentity
```
```rb
# db/migrate/*_create_account_identities.rb
class CreateAccountIdentities < ActiveRecord::Migration
  def change
    create_table :account_identities do |t|
      t.references :account, null: false, foreign_key: { on_delete: :cascade }
      t.string :provider, null: false
      t.string :uid, null: false
      t.jsonb :info, null: false, default: {} # adjust JSON column type for your database

      t.timestamps

      t.index [:provider, :uid], unique: true
    end
  end
end
```
```rb
# app/models/account_identity.rb
class AcccountIdentity < ApplicationRecord
  belongs_to :account
end
```
```rb
# app/models/account.rb
class Account < ApplicationRecord
  has_many :identities, class_name: "AccountIdentity"
end
```

Next, let's add a POST button pointing to the request URL to our login form:

```erb
<%= button_to "Login via Facebook", "/auth/facebook",
  method: :post, data: { turbo: false }, class: "btn btn-link p-0" %>
```

Finally, let's implement the OmniAuth callback endpoint on our Rodauth
controller:

```rb
# config/routes.rb
Rails.application.routes.draw do
  # ...
  get "/auth/:provider/callback", to: "rodauth#omniauth"
end
```
```rb
# app/controllres/rodauth_controller.rb
class RodauthController < ApplicationController
  def omniauth
    auth = request.env["omniauth.auth"]

    # attempt to find existing identity directly
    identity = AccountIdentity.find_by(provider: auth["provider"], uid: auth["uid"])

    if identity
      # update any external info changes
      identity.update!(info: auth["info"])
      # set account from identity
      account = identity.account
    end

    # attempt to find an existing account by email
    account ||= Account.find_by(email: auth["info"]["email"])

    # disallow login if account is not verified
    if account && account.status != rodauth.account_open_status_value
      redirect_to rodauth.login_path, alert: rodauth.unverified_account_message
      return
    end

    # create new account if it doesn't exist
    unless account
      account = Account.create!(email: auth["info"]["email"], status: rodauth.account_open_status_value)
    end

    # create new identity if it doesn't exist
    unless identity
      account.identities.create!(provider: auth["provider"], uid: auth["uid"], info: auth["info"])
    end

    # load the account into the rodauth instance
    rodauth.account_from_login(account.email)

    rodauth_response do # ensures any `after_action` callbacks get called
      # sign in the loaded account
      rodauth.login("omniauth")
    end
  end
end
```

[OmniAuth]: https://github.com/omniauth/omniauth
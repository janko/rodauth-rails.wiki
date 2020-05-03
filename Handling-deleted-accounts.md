In development you might occasionally delete user account records, which could leave your browser logged in as a deleted user account.

You can handle this by checking whether the authenticated account exists in the database, and clearing the session in this case:

```rb
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  # ...
  before_action :check_account

  private

  def check_account
    current_account if rodauth.authenticated?
  rescue ActiveRecord::RecordNotFound
    rodauth.logout
    redirect_to rodauth.login_path, alert: "The account was deleted"
  end
  # ..
end
```
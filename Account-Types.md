When using multiple Rodauth configurations, you can differentiate types of account records in the database either by using separate tables, or by storing the account type in a shared table.

## Shared tables

By default, different Rodauth configurations will use the same database tables. To differentiate types of accounts in the database, you can create a custom column on the accounts table to store the account type:

```sh
$ rails generate migration add_type_to_accounts
```
```rb
# db/migrate/*_add_type_to_accounts.rb
class CreateAccountTypes < ActiveRecord::Migration
  def change
    add_column :accounts, :type, :string, null: false, default: "main"
  end
end
```
```sh
$ rails db:migrate
```

If you're using Active Record, you'll need to disable single-table inheritance for the account model, since it will try to use the `type` column by default (or you can use a different column name, e.g. `kind`):

```rb
# app/models/account.rb
class Account < ApplicationRecord
  self.inheritance_column = nil # free up the "type" column
  # ...
end
```

In your shared Rodauth configuration, you can then fill the account type on account creation, and constrain account retrieval only to accounts belonging to the current configuration:

```rb
# app/misc/rodauth_base.rb
class RodauthBase < Rodauth::Rails::Auth
  configure do
    # ...
    before_create_account { account[:type] = account_type }
  end

  private

  def account_table_ds
    super.where(type: account_type)
  end

  def account_type
    self.class.configuration_name&.to_s || "main"
  end
end
```
```rb
# app/misc/rodauth_main.rb
class RodauthMain < RodauthBase
  # uses "main" account type
end
```
```rb
# app/misc/rodauth_admin.rb
class RodauthAdmin < RodauthBase
  # uses "admin" account type
end
```
```rb
# app/misc/rodauth_app.rb
class RodauthApp < Rodauth::Rails::App
  configure RodauthMain
  configure RodauthAdmin, :admin
  # ...
end
```

## Dedicated tables

If you want a secondary Rodauth configuration to use its own database tables, you'll need to create them manually, and then specify the name of each table:

```rb
class RodauthAdmin < Rodauth::Rails::Auth
  configure do
    accounts_table :admins # base feature
    password_hash_table :admin_password_hashes # base feature (if using database authentication functions)
    verify_account_table :admin_verification_keys # verify_account feature
    verify_login_change_table :admin_login_change_keys # verify_login_change feature
    reset_password_table :admin_password_reset_keys # reset_password feature
    remember_table :admin_remember_keys # remember feature
    # email_auth_table :admin_email_auth_keys # email_auth feature
    # otp_keys_table :admin_otp_keys # otp feature
    # sms_codes_table :admin_sms_codes # sms_codes feature
    # recovery_codes_table :admin_recovery_codes # recovery_codes feature
    # webauthn_keys_table :admin_webauthn_keys # webauthn feature
    # webauthn_user_ids_table :admin_webauthn_user_ids # webauthn feature
    # account_login_failures_table :admin_login_failures # lockout feature
    # account_lockouts_table :admin_lockouts # lockout feature
    # active_sessions_table :admin_active_session_keys # active_sessions feature
    # account_activity_table :admin_activity_times # account_expiration feature
    # password_expiration_table :admin_password_change_times # password_expiration feature
    # single_session_table :admin_session_keys # single_session feature
    # audit_logging_table :admin_authentication_audit_logs # audit_logging feature
    # previous_password_hash_table :admin_previous_password_hashes # disallow_password_reuse feature
    # jwt_refresh_token_table :admin_jwt_refresh_keys # jwt_refresh feature

    # active_sessions_account_id_column :admin_id
    # audit_logging_account_id_column :admin_id
    # webauthn_keys_account_id_column :admin_id
    # previous_password_account_id_column :admin_id
    # jwt_refresh_token_account_id_column :admin_id
  end
end
```
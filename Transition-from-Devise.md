#Transitioning from Devise to Rodauth-rails.

## in routes.rb

One often sees authentication dependent root paths as such:

```
  authenticated :user do
    root to: "pages#home", as: :authenticated_root
  end
  unauthenticated do
    root to: "pages#welcome"
  end
```

This, does not work with Rodauth-rails. 

The following is not pretty but:

```
  constraints -> (r) { !r.env["rodauth"].authenticated? } do
    root 'pages#welcome'
  end

  constraints -> (r) { r.env["rodauth"].authenticated? } do
    root to: 'pages#home', as: :authenticated_root
  end
```

## ActiveRecord Callbacks

Because Rodauth uses Sequel to interact with the database ActiveRecord callbacks are never called.
Look in 'app/misc/rodauth_main.rb' for 'after_create_account'.
Even if you are using User as your model, the access you have is to 'account_id' which will allow for User.find(account_id).  Your callbacks cannot be private but you will be able to call them here.

```
    after_create_account do
      # puts "**************  Rodauth after_create_account USER #{account_id}   *****************"
      u = User.find account[:id]
      u.callback_1
      u.callback_2
    end
```


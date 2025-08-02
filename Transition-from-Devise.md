For those transitioning from Devise to Rodauth-rails.


### in routes.rb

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

You might find yourself needing to disable predefined Rodauth routes.

Like if you have configuration for Admin account and you don't want to be able to create admins using the registration form but only from the console.

Solution is to add
`create_account_route nil`
to your RodauthAdmin configure block

And `RodauthApp.rodauth(:admin).create_account(login: "user@example.com", password: "secret")` will still work in your console.

(Don't forget to enable :internal_request in configuration)
This guide talks you though how to set up your app to use the authentications generators. The first few steps are to set up a working test app, with the required setup.

## Set up the test app

For the purposes of this guide, we'll create a new rails app...

    # Create the Rails app
    rails new orthodox-test
    cd orthodox-test

...install the orthodox gem...

    # Create the Rails app
    bundle add orthodox --group=development

and a couple of user models.

    # Create two different models for testing authentication with and without 2FA
    rails g model User email password_digest
    rails g model Admin email password_digest
    
Add the orthodox layout helpers (to avoid missing method errors from templates later).

    rails g layout_helper    


Now, migrate the database...

    rails db:migrate
    
and add password support for these models...

    bundle add bcrypt
    

 
``` ruby
# app/models/admin.rb
class Admin < ApplicationRecord
  has_secure_password
end
```


``` ruby
# app/models/user.rb
class User < ApplicationRecord
  has_secure_password
end
```

Create a dashboard for each namespace, so we have somewhere to direct our users once they have signed in...

    rails g controller admins/dashboards show
    rails g controller users/dashboards show
    
... and remove the boilerplate code to avoid errors.

 
``` ruby
# app/controllers/admins/dashboards_controller.rb
# frozen_string_literal
class Admins::DashboardsController < Admins::BaseController
end
```


``` ruby
# app/controllers/users/dashboard_controller.rb
# frozen_string_literal
class Users::DashboardsController < Users::BaseController
end
```


Finally, add some routes in our `routes.rb` file...

``` ruby

  namespace :users do
    resource :dashboard
  end
  
  namespace :admins do
    resource :dashboard
  end
  
  root to: "users/dashboards#show"
  
```

## Set up RSpec

We need to use Rspec as our testing framework, so let's install that now...

    bundle add rspec-rails
    
    rails g rspec:install

*Note, you may have to run the test DB migrations too*

    rails db:migrate RAILS_ENV=test
    
**Remember to uncomment the following line in your `rails_helper.rb` file**. Without this step, the helper files that are copied into `spec/support` won't be loaded automatically.

```` ruby
  Dir[Rails.root.join('spec', 'support', '**', '*.rb')].each { |f| require f }
````

## Create seed records

Create some DB records for signing in and out of the DB with...

    rails c
    > User.create email: "you@example.com", password: "password"
    > Admin.create email: "you@example.com", password: "password"
    
Close the console.

## Install the authentication files

### Vanilla authentication

    rails g authentication Member
    
This should add a whole bunch of files to your application, including controllers, models, concerns, views, and specs.

### Make it easier to navigate

To make it easier for you to test manually just now, add the following link to `app/views/users/dashboards/show.html.slim`...

``` slim
= link_to("Sign out", users_session_path, method: :delete)
```

### Automated testing 

Run the specs now to see that everything is put in place and working correctly.

    rspec spec

You might have to make a few tweaks, depending on your app, to ensure everything passes as expected.

### Test it yourself

Boot up the Rails server and test the app yourself. You should see the sign in page. Sign in with the credentials you set for the User you just created, and you should be taken to the dashboard page.

Click the link you just added to sign back out.


### Two-factor authentication

If 2FA (or TFA) Two-Factor Authentication is required, you can pass this in as an option when running the generator.

*Note: This will update the `authentication.rb.` concern in the controllers dir with some extra code. It's totally fine to let the generator overwrite that.*

Let's generate some authentication for our admins:

    rails g authentication Admin --two-factor=true

Run the specs, to make sure everything is working as expected:

    rspec spec
    
Now, add a couple of helpful links to the admins dashboard `app/views/admins/dashboards/show.html.slim` to make it easier to navigate:

    / Link for signing out of the admin area
    p = link_to("Sign out", admins_session_path, method: :delete)
    
    - if !current_admin.tfa?
      p = link_to("Activate 2FA", admins_tfa_path, method: :post)
    - else
      p = link_to("De-activate 2FA", admins_tfa_path, method: :delete)
      
Try out these links in the browser. You should be able to activate and de-activate 2FA for your admin users!

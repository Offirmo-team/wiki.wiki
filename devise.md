***Devise*** est la gemme d'authentification user/mot de passe et compagnie actuellement la plus utilisée dans la communauté [[rails|RoR]].


Message d'installation :
```bash
===============================================================================
Some setup you must do manually if you haven't yet:

 1. Setup default url options for your specific environment. Here is an
    example of development environment:

      config.action_mailer.default_url_options = { :host => 'localhost:3000' }

    This is a required Rails configuration. In production it must be the
    actual host of your application

 2. Ensure you have defined root_url to *something* in your config/routes.rb.
    For example:

      root :to => "home#index"

 3. Ensure you have flash messages in app/views/layouts/application.html.erb.
    For example:

      <p class="notice"><%= notice %></p>
      <p class="alert"><%= alert %></p>

===============================================================================
```



Voir aussi :
* http://stackoverflow.com/questions/3681827/how-to-auto-generate-passwords-in-rails-devise
* http://www.tonyamoyal.com/2010/07/28/rails-authentication-with-devise-and-cancan-customizing-devise-controllers/
* http://zyphmartin.com/blog/manage-users-with-devise-and-cancan
*
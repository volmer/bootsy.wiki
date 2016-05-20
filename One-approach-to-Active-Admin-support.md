This is how Bootsy can be integrated in Active Admin:

# 0. Follow standard bootsy gem setup procedures
[Instructions here :-)](https://github.com/volmer/bootsy#installation)

# 1. Include helpers in Application controller

```
class ApplicationController < ActionController::Base
  # Prevent CSRF attacks by raising an exception.
  # For APIs, you may want to use :null_session instead.
  protect_from_forgery with: :exception
  
...

  helper Bootsy::Engine.helpers  
end
```

# 2. Create a custom design member action
This is one possible solution, but it can also be done in the Edit.
I thought keeping the edit allowing me to directly edit the HTML useful.

```
ActiveAdmin.register MyResource do

...
  action_item :design, only: :show do
    link_to("Design", design_admin_my_resource_path(my_resource), :class => "member_link")
  end

  member_action :design, method: :get do
    @my_resource = resource
  end

  member_action :save_design, method: :post do
    @my_resource = resource
    @my_resource.template = params["my_resource"]["template"]
    @my_resource.save
    redirect_to design_admin_my_resource_path(@my_resource), notice: "My Model template saved successfully!"
  end
```

# 3. View for my custom design action
Location: app/views/admin/my_resource/design.html.erb
```
<%= form_for @my_resource, url: {action: "save_design"}, method: :post do |f| %>
<div class="panel">
  <div class="panel-contents">
    <fieldset class="input">
      <div class="attributes_table col-md-8" id="my_resource_design_attributes_table">
        <%= f.label :template %>
        <%= f.bootsy_area :template %>
      </div>
    </fieldset>
  </div>
</div>
<%= f.submit %>
<% end %>
```

# 4. I also needed this:
Location: app/assets/javascripts/active_admin.js.coffee
```
 #= require bootstrap-sprockets
 #= require bootsy
```
Location: app/assets/stylesheets/active_admin.css.scss
```
 @import "bootstrap-sprockets";
 @import "bootstrap";
 @import "bootsy";
```
Location: config/initializers/assets.rb
```
Rails.application.config.assets.precompile += %w( bootsy/gallery-loader.gif )
```

# 5. Some issues with layout
**FYI:** *I did had some issues with the whole app CSS but I am not sure if it was due to importing CSS required for Bootsy or for another HTML/JS/CSS SPA I bundled along with the AA app*


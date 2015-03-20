#MCV
## Model
[Shop](https://github.com/Sabrout/Kenllen/blob/CreateShop/app/models/shop.rb)
## Controller
[shops_controller](https://github.com/Sabrout/Kenllen/blob/CreateShop/app/controllers/shops_controller.rb)
##Helper
None Used
##Views
[New](https://github.com/Sabrout/Kenllen/blob/CreateShop/app/views/shops/new.html.erb)
#In-depth
##Controller
###Methods Available 
####Public Methods
new: calls a form for the user to insert the information of the shop he/she wants to create.
create: takes input from the textfields in the view and creates a shop with the entered
####Private Methods
shop_params: methods used for security purposes (allow specific fields to be accessed).
##Helper
None Used
##Views
new: uses [Shops Stylesheet](https://github.com/Sabrout/Kenllen/blob/CreateShop/app/assets/stylesheets/shops.scss)
and
[Application Stylesheet] (https://github.com/Sabrout/Kenllen/blob/CreateShop/app/assets/stylesheets/application.css)

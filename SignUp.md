#MCV
* ##Model
[UserModel](https://github.com/Sabrout/Kenllen/blob/signup/app/models/user.rb)
* ##Controller
[SessionController](https://github.com/Sabrout/Kenllen/blob/signup/app/controllers/sessions_controller.rb)
* ##Helper
[SessionsHelper](https://github.com/Sabrout/Kenllen/blob/signup/app/helpers/sessions_helper.rb)
* ##Views
[SignUp View](https://github.com/Sabrout/Kenllen/blob/signup/app/views/sessions/view_signup.html.erb)
#In-depth
* ##Controller
###Methods Available 
####Public Methods
create: Takes values from textfields and creates a user model in the database.
view_signup: Generates a sign up form.
####Private Methods
user_params: methods used for security purposes (allow specific fields to be accessed).
* ##Helper
None Used
* ##Views
* #view_signup
view_signup: a form for signup with the following fields
* First Name 
* Last Name
* User Name
* Password
* Password Confirmation
* Email
* Email Confirmation
* Phone
view_signup: uses [SessionsStyleSheet](https://github.com/Sabrout/Kenllen/blob/signup_view/app/assets/stylesheets/sessions.scss)
view_signup: [view_signup](https://github.com/Sabrout/Kenllen/blob/signup_view/app/views/sessions/view_signup.html.erb)
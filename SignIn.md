#MCV
## Model
[UserModel](https://github.com/Sabrout/Kenllen/blob/signup/app/models/user.rb)
## Controller
[SessionController](https://github.com/Sabrout/Kenllen/blob/signup/app/controllers/sessions_controller.rb)
##Helper
[SessionsHelper](https://github.com/Sabrout/Kenllen/blob/signup/app/helpers/sessions_helper.rb)
##Views
[SignUp View](https://github.com/Sabrout/Kenllen/blob/signup/app/views/sessions/view_signin.html.erb)
#In-depth
##Controller
###Methods Available 
####Public Methods
login: Takes values from textfields and logs in a user.
view_signin: Generates a sign in form.
logged_in?: checks whether a user is logged in or not (by checking the sessions hash)
logout: logs out a current logged in user
##Helper
###Methods Available
log_in:logs a user in (saving in the session hash) 
current_user:returns the currently logged in user
logged_in?:checks whether a user is logged in (boolean function)
log_out:logs a user out
remember:remember a user to be logged in with a cookie
forget:forget a user by deleting the given token
##Views
###view_signup
view_signin: a form for signIn with the following fields
* User Name
* Password
* check box for remember me (login with cookie option)
view_signin: uses [SessionsStyleSheet](https://github.com/Sabrout/Kenllen/blob/signup_view/app/assets/stylesheets/sessions.scss)
view_signup: [view_signup](https://github.com/Sabrout/Kenllen/blob/signup_view/app/views/sessions/view_signin.html.erb)
## Models
### User
Has the following validations
non of the following can be blank
* first name: Maximum length is 12 chars
* last name: Maximum length is 12 chars
* user name: Minimum length is 4 chars and 12 chars as maximum length and its a unique field
* password: Minimum length is 6 chars and maximum length is 12 chars
* phone: Minimum length is 6 chars and maximum length is 12 chars
* email: is unique and has a confirmation field

Has the following methods
* remember: remembers a user
* User.new_token:generate a string (token) for the user
* User.digest:hashes the given string to be saved in the database 
* authenticated?(password):checks if a given password matches the one in the database 
* forget:deletes the token in the database
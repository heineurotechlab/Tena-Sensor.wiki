This page provides step-by-step instructions on how to use the T'ena Sensor App.

# 1. Loading
When the user opens the app, the user will be greeted with a screen depicting the app's logo and slogan.

<img width="251" alt="Loading" src="https://user-images.githubusercontent.com/52586334/211232399-2c8162bd-6666-4443-a9a2-858f90e632ef.png">

The user will not need to do anything during this time and should be taken to the next page after ~3 seconds.

# 2. Sign-In Methods
The user will be asked to sign in before using the app. They will have 4 options: _Sign In_, _Register_, _Register with Google_, and _Register with LinkedIn_.

<img width="252" alt="LogInOptions" src="https://user-images.githubusercontent.com/52586334/211232943-4dec3997-3a09-40e5-ab33-38d8bb7ae3e3.png">

Each of the four options will have the following effects:

**Sign In** - The user will be taken to the Sign-In Page where they will be asked to enter their existing username and password.

**Register** - The user will be taken to the Register Page where they will be asked to enter a new username and password.

**Register with Google** - TO-DO; This option has not yet been implemented and will currently bypass the login if selected, taking the user directly to the Home Page.

**Register with LinkedIn** - TO-DO; This option has not yet been implemented and will currently bypass the login if selected, taking the user directly to the Home Page.

# 3. Sign-In Page
The user will be asked to enter their existing username and password.

<img width="253" alt="SignIn" src="https://user-images.githubusercontent.com/52586334/211233474-e2308a83-3cfc-4311-b810-2d79fa6ee155.png">

Signing in has the following constraints:

* Account credentials are stored on Firebase, so an internet connection is required to sign in.
* Username field must not be empty and will display an error notification if entered.
* Password field must not be empty and will display an error notification if entered.
* If credentials do not exist, an error notification will be displayed.

TO-DO: _Forget Password_ has not yet been implemented and will do nothing if selected.

If sign-in is successful, user will be taken to the Home Page.

# 4. Register Page
The user will be asked to enter their desired username and a qualifying password.

<img width="251" alt="Register" src="https://user-images.githubusercontent.com/52586334/211243208-f1c70df0-4aee-4aba-a5dd-9390d1e69551.png">

Registering has the following constraints:

* Account credentials are stored on Firebase, so an internet connection is required to register.
* Username field must not be empty and will display an error notification if entered.
* Password field must be at least 6 characters long and will display an error notification if fewer are entered.

If register is successful, credentials will be saved on Firebase and user will be taken to the Home Page.
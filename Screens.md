# Login

`~/screens/Login`

The first page that a user will see, the Login page offers the user the ability to log in to an existing account.  If no accounts is found, the user will not be able to log in.

### Functions

`handleLogin()` - Queries Firebase on submit to check if a user's entered credentials match with an existing user. If no user is found, `false` is returned and the user will be suggested to register a new account or check the spelling on their password.

`useEffect` - If a user is authenticated, the app will redirect the user to the dashboard screen.


# SignUp
An alternative first page the user will see, this screen allows the user to register their email inside of the app's Firebase database.

### Functions
`handleSignUp()` - If the entered confirmation input and the entered password match, this function will register the user inside of the connected Firebase database.

`confirmPassword()` - Returns a boolean depending on if the inputs match.

`useEffect` - If a user is authenticated, the app will redirect the user to the dashboard screen.


# Dashboard

The splash screen for authenticated user, this screen holds the user's insights as well as links to more specific data.
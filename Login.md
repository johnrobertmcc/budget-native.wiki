# Login

`~/screens/Login`

The first page that a user will see, the Login page offers the user the ability to log in to an existing account.  If no accounts is found, the user will not be able to log in.

### Functions

`handleLogin.js` - Queries Firebase on submit to check if a user's entered credentials match with an existing user. If no user is found, `false` is returned and the user will be suggested to register a new account or check the spelling on their password.

`useEffect` - If a user is authenticated, the app will redirect the user to the dashboard screen.

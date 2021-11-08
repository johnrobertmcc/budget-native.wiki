`~/screens/SignUp`
# SignUp

An alternative first page the user will see, this screen allows the user to register their email inside of the app's Firebase database.

### Functions
`handleSignUp()` - If the entered confirmation input and the entered password match, this function will register the user inside of the connected Firebase database.

`confirmPassword()` - Returns a boolean depending on if the inputs match.

`useEffect` - If a user is authenticated, the app will redirect the user to the dashboard screen.


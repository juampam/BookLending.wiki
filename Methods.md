# Methods

# UserController Class Explanation

The `UserController` class manages user-related functionalities in the BookLending App. Let's break down each method and their relationships:

## Constructor (`UserController()`)

The constructor initializes an instance of the `User` class and sets the path for the user database file.

## `checkUsers(String username)`

This method checks if a user with the given username already exists in the user database. It reads the user database file and returns a boolean indicating whether the user exists.

## `createUser(String username, String password, boolean premium)`

Creates a new user and adds them to the user database. Checks if the username is already taken using `checkUsers`. If not taken, appends the new user details to the user database file.

## `login(String username, String password)`

Validates user credentials during login. Reads the user database file, checks for the provided username, and verifies the password. If successful, it creates a session file (`.user`) with the username and premium status.

## `logOut()`

Logs out the user by clearing the session file.

## `listBooks()`

Displays a formatted list of books from the books database file. Determines column widths for proper alignment before printing.

## `lendBook(String user, int targetId)`

Handles the book lending process. Checks user premium status and book lending limits before allowing the transaction. Updates the user's book count and writes the transaction to the user-specific book database.

## `switchPlan(String user)`

Switches a user's plan from base to premium. Updates the user database file and creates a temporary file for the update.

### Helper Methods

- `fileExists(String fileName)`: Checks if a file exists at the given path.
- `writeToFile(String value, String outputFile, boolean append)`: Writes a value to a file, optionally appending.
- `createEmptyFile(String user)`: Creates an empty book database file for a new user.

### Method Relationships

- `createUser` calls `checkUsers` to ensure the username is not taken before creating a new user.
- `login` reads from the user database, utilizing `checkUsers` indirectly to validate credentials.
- `lendBook` interacts with the book database and user-specific book databases, utilizing helper methods.

This breakdown gives an overview of how each method contributes to the functionality of the `UserController` in the BookLending App.

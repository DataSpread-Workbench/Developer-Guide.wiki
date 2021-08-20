## Introduction
JWT token authentication

## Description
- Creating a JWT token on valid login that is return to the Frontend 
- extractUserFromToken Gets the user from the JWT token only if it is valid (not expired and not malformed), otherwise it returns an error
Added extractUserFromToken (getting the user from the token) in routes previous isLoginValid (using username and password)
- It is necessary to export an ACCESS_SECRET environment variable for the token to be encoded/decoded
export ACCESS_SECRET=12345678901234567890

### File List
utils/utils.go

### Dependencies


## Limitation and Improvement

Detailed descriptions for each limitation and possible improvement. Use example to illustrate when possible.

## Related Pull Requests

List all the pull requests related to the current component.
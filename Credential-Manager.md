## Introduction
JWT token based authentication (persistent state)

## Description
- Creating a JWT token on valid login that is return to the Frontend 
- extractUserFromToken Gets the user from the JWT token only if it is valid (not expired and not malformed), otherwise it returns an error
Added extractUserFromToken (getting the user from the token) in routes previous isLoginValid (using username and password)
- It is necessary to export an ACCESS_SECRET environment variable for the token to be encoded/decoded
export ACCESS_SECRET=12345678901234567890
- Frontend use localStorage "ds_token" field to store JWT token and sent it through Authorization header to backend. 

### File List
utils/utils.go

### Dependencies


## Limitation and Improvement

N/A

## Related Pull Requests

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/56

https://github.com/DataSpread-Workbench/DataspreadFrontend/pull/53
## Introduction
JWT token based authentication (persistent state).  
This part on Golang-end creates a JWT token upon a valid login, and this token will be sent to the Frontend. The frontend keeps received token and carries it on each http request and on Websocket initialization. The backend validates JWT token from the frontend to authenticate user. 

## Description
- Golang-end function **CreateToken** creates a token using ACCESS_SECRET variable and key.
- In **Login** function, a valid login will send token and its expiration timestamp to the frontend.
- **extractUserFromToken** consists of two parts: **ExtractToken** and **checkUserToken**. 
- **ExtractToken** reads token from HTTP header
- **checkUserToken** validates token and extract user info from it (check is a token is expired or malformed, i.e. signature mismatched)
- ACCESS_SECRET environment variable should be configured for the token creation. e.g. export ACCESS_SECRET=12345678901234567890
- Frontend uses _window.localStorage_ "ds_token" field to store JWT token.
- Frontend sends JWT token through _Authorization_ HTTP header to the backend. 
- More about JWT token: https://jwt.io/

### File List
golang:utils/utils.go  
frontend:src/utils/api/index.ts  
frontend:src/components/LoginPage.jsx  

### Dependencies
github.com/vladimiroff/jwt-go/v3  

## Limitation and Improvement
1. Do we need to encrypt token since payload part is plaintext  

## Related Pull Requests

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/56
https://github.com/DataSpread-Workbench/DataspreadFrontend/pull/53
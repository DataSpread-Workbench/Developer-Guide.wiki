<!--To be completed by Yunqian and James-->

## Introduction

The frontend (React.js) interacts with the middle-end (Golang) with a set of API. This page includes the API list and related helper functions in frontend and middle-end. Also, since the current implementation of the frontend is not well organized into separate modules, this page shall also include information about some modules.

## Description

### Related Files

* **Frontend (React.js)**
  * [`src/utils/api/index.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/index.ts): This file includes functions that make HTTP requests to the middle-end and parse the responses.
  * [`src/utils/api/datamanager.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/datamanager.ts): This file includes functions related to data manager that serve as the same purpose described above.
  * [`src/utils/api/edithistory.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/edithistory.ts): This file includes functions related to edit history (i.e. undo and redo) that serve as the same purpose described above.

* **Middle-end (Golang)**
  * [`pkg/routes/routes.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/routes/routes.go): This file includes functions that process the frontend requests and communicate with the backend (by calling backend functions).
  * [`pkg/payload/payload.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/payload/payload.go): This file contains data structures that serve as payloads and headers for the API requests in the webserver.
  * [`pkg/utils/utils.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/utils/utils.go): This file includes utility functions that are used by functions handling API requests.


### Modules and Detailed Description
Below are handling functions in the middle end (in `pkg/routes/routes.go`) classified by modules and corresponding API, if any.

#### Account and credentials
This module includes helper functions and API for the authentication system.

The authentication system uses a [JWT token](https://jwt.io/). Golang-end creates a JWT token upon a valid login with a **CreateToken** function using an ACCESS_SECRET environment variable (e.g. `export ACCESS_SECRET=12345678901234567890`) and key. This token, together with its expiration timestamp, will be sent to the Frontend, which uses _window.localStorage_ "ds_token" field to store the token. The frontend keeps received token and carries it on each http request and on Websocket initialization.  Frontend sends JWT token through _Authorization_ HTTP header to the backend, and the backend validates JWT token from the frontend to authenticate user with **extractUserFromToken**. **extractUserFromToken** consists of two parts: **ExtractToken** and **checkUserToken**: **ExtractToken** reads token from HTTP header, while **checkUserToken** validates token and extract user info from it (check is a token is expired or malformed, i.e. signature mismatched).

Related functions and APIs are listed as followed:

* **Login()**: checks if the username, password pair is valid
  * `POST` `/login`
    * Data: `username`, `password`
    * Example request:
    ```
    POST https://localhost:8081/login
    JSON Parameters:
    {
        "username": "user1",
        "password": "password1"
    }
    ```
* **SignUp()**: adds the username with password to `userdata/login.dat` if the username has not been previously added
  * `POST` `/signup`
    * Data: `username`, `password`
    * Example request:
    ```
    POST https://localhost:8081/signup
    JSON Parameters:
    {
        "username": "user1",
        "password": "123456"
    }
    ```
* **GetCredentials()**: gets credential from `userdata/username.dat`
  * `GET` `/credentials`
    * Example request:
    ```
    GET https://localhost:8081/credentials
    ```
* **AddCredentials()**: adds credential to `userdata/username.dat`
  * `POST` `/addcredentials`
    * Data: credential data
    * Example request:
    ```
    POST https://localhost:8081/addcredentials
    JSON Parameters:
    {
        "dbType": "mysql",
        "host": "localhost",
        "port": "3306",
        "username": "root",
        "password": "123456"
    }
    ```
* **RemoveCredentials()**: removes credential from `userdata/username.dat`
  * `POST` `/removecredentials`
    * Data: `id`
    * Example request:
    ```
    POST https://localhost:8081/removecredentials
    JSON Parameters:
    {
        "id": "12345"
    }
    ```

#### Dataspread
The following functions and APIs correspond to DataSpread operations.
* **GetDataSpreadList()**: read request with username and find data from `userdata/username.dat`
  * `GET` `/dataspreadlist`
    * Example request:
    ```
    GET https://localhost:8081/dataspreadlist
    ```
* **AddDataSpread()**: adds new DataSpread json object to `dbdata/datapreadId.json`
  * `POST` `/adddataspread`
    * Data: `name`, `credentialsId`, `database`
    * Example request:
    ```
    POST https://localhost:8081/adddataspread
    JSON Parameters:
    {
        "name": "dataspread_name",
        "credentialsId": "1234",
        "database": "database_name"
    }
* **OpenDataSpread()**: opens the dataspread from `dbdata/datapreadId.json` if not in memory and the user has been verified. It shall then keep reading messages from the web socket and call subroutines bases on the content of the messages (See the "Sheets", "Cells", "Rows", and "Columns" sections for the subroutines).
  * `/opendataspread?dataSpreadId={dataspread_id}`

#### Database
These helper functions and APIs correspond to low-level backend database (e.g. MySQL) operations.
* **PrepareDB()**: prepares connections and statements when logging in
* **GetDatabaseNames()**: gets database names with credentialId from `userdata/username.dat`
  * `GET` `/databasenames`
    * Parameters: `credentialsId`
    * Example request:
    ```
    GET https://localhost:8081/databasenames/1234
    ```
* **GetTableNames()**: gets table names from `dbdata/dataSpreadId.json`
  * `GET` `/tablenames`
    * Parameters: `dataSpreadId`
    * Example request:
    ```
    GET https://localhost:8081/tablenames/12345
    ```
* **GetSheetList()**:  gets sheet list from `dbdata/dataSpreadId.json` if not already in memory
  * `GET` `/sheetlist`
    * Parameters: `dataSpreadId`
    * Example request:
    ```
    GET https://localhost:8081/sheetlist/12345
    ```
* **GetColumnNames()**: gets column list from `dbdata/dataSpreadId.json`
  * `GET` `/columnnames`
    * Parameters: `tableName`, `dataSpreadId`
    * Example request:
    ```
    GET https://localhost:8081/columnnames/table_1_name/12345
    ```

#### Sheet operation subroutines (see `OpenDataSpread()`)
These helper functions are related to reading and editing sheets. They are subroutines of the `OpenDataSpread()` function mentioned above.
* Sheets
  * **addSheet()**: adds a new sheet to dataspread
  * **updateStyles()**: updates sheets style
* Cells
  * **updateCursorCell()**: updates cell pointed by cursor
  * **getMetadata()**: gets metadata from table region (row, column)
  * **getAllData()**: gets all data from table
  * **getStyles()**: gets sheets style
  * **updateCell()**: updates the cell (add and calculate formula)
* Rows
  * **getRowRange()**: gets the range of the row
  * **updateRow()**: updates a row
  * **insertRow()**: inserts a row
  * **deleteRows()**: deletes a row
  * **moveRows()**: moves rows
  * **sortRows()**: sorts rows
  * **swapRows()**: swaps rows
* Columns
  * **insertColumn()**: inserts a column
  * **deleteColumns()**: deletes columns

### File list
* **Frontend (React.js)**
  * [`src/utils/api/index.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/index.ts)
  * [`src/utils/api/datamanager.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/datamanager.ts)
  * [`src/utils/api/edithistory.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/edithistory.ts)

* **Middle-end (Golang)**
  * [`pkg/routes/routes.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/routes/routes.go)
  * [`pkg/payload/payload.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/payload/payload.go)
  * [`pkg/utils/utils.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/utils/utils.go)

## Limitations and Improvement: 
- Recheck whether we need to encrypt token since payload part is plaintext

## Related Pull Requests
- https://github.com/DataSpread-Workbench/DataspreadBackend/pull/56
- https://github.com/DataSpread-Workbench/DataspreadFrontend/pull/53
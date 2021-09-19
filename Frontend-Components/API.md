<!--To be completed by Yunqian and James-->

## Introduction

The frontend (React.js) interacts with the middle-end (Golang) with a set of API. This page includes the API list and related helper functions in frontend and middle-end.

## File List

#### Frontend (React.js)
* [`src/utils/api/index.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/index.ts): This file includes functions that make HTTP requests to the middle-end and parse the responses.
* [`src/utils/api/datamanager.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/datamanager.ts): This file includes functions related to data manager that serve as the same purpose described above.
* [`src/utils/api/edithistory.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/edithistory.ts): This file includes functions related to edit history (i.e. undo and redo) that serve as the same purpose described above.

#### Middle-end (Golang)

* [`pkg/routes/routes.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/routes/routes.go): This file includes functions that process the frontend requests and communicate with the backend (by calling backend functions).
* [`pkg/payload/payload.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/payload/payload.go): This file contains data structures that serve as payloads and headers for the API requests in the webserver.
* [`pkg/utils/utils.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/utils/utils.go): This file includes utility functions that are used by functions handling API requests.

## API and handling functions

#### Pre-Load
* **PrepareDB()**: prepare connections and statements when logging in


#### Account
* **Login()**: checks if the username, password pair is valid
  * `POST` `/login`
    * Data: `username`, `password`
* **SignUp()**: adds the username with password to `userdata/login.dat` if the username has not been previously added
  * `POST` `/signup`
    * Data: `username`, `password`

#### Credentials
* **GetCredentials()**: gets credential from `userdata/username.dat`
  * `GET` `/credentials`
* **AddCredentials()**: adds credential to `userdata/username.dat`
  * `POST` `/addcredentials`
    * Data: 
* **RemoveCredentials()**: removes credential from `userdata/username.dat`
  * `POST` `/removecredentials`
    * Data: `id`

#### Dataspread
* **GetDataSpreadList()**: read request with username and find data from `userdata/username.dat`
  * `GET` `/dataspreadlist`
* **AddDataSpread()**: adds new DataSpread json object to `dbdata/datapreadId.json`
  * `POST` `/adddataspread`
    * Data: `name`, `credentialsId`, `database`
* **OpenDataSpread()**: opens the dataspread from `dbdata/datapreadId.json` if not in memory and the user has been verified
  * `/opendataspread?dataSpreadId={dataspread_id}`

#### Database

* **GetDatabaseNames()**: gets database names with credentialId from `userdata/username.dat`
  * `GET` `/databasenames`
    * Parameters: `credentialsId`
* **GetTableNames()**: gets table names from `dbdata/dataSpreadId.json`
  * `GET` `/tablenames`
    * Parameters: `dataSpreadId`
* **GetSheetList()**:  gets sheet list from `dbdata/dataSpreadId.json` if not already in memory
  * `GET` `/sheetlist`
    * Parameters: `dataSpreadId`
* **GetColumnNames()**: gets columnlist from `dbdata/dataSpreadId.json`
  * `GET` `/columnnames`
    * Parameters: `tableName`, `dataSpreadId`

#### Sheets
* **addSheet()**: adds a new sheet to dataspread
* **updateStyles()**: update sheets style

#### cells
* **updateCursorCell()**: updates cell pointed by cursor
* **getMetadata()**: gets metadata from table region (row, column)
* **getAllData()**: gets all data from table
* **getStyles()**: gets sheets style
* **updateCell()**: updates the cell (add and calculate formula)

#### Rows
* **getRowRange()**: gets the range of the row
* **updateRow()**: updates a row
* **insertRow()**: inserts a row
* **deleteRows()**: deletes a row
* **moveRows()**: moves rows
* **sortRows()**: sorts rows
* **swapRows()**: swaps rows

#### Columns
* **insertColumn()**: inserts a column
* **deleteColumns()**: deletes columns


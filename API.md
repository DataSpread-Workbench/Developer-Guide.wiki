<!--To be completed by Yunqian and James-->

## Introduction

This page describes how the frontend (React.js) uses the API to interact with the middle-end (Golang).

## File List

#### Frontend (React.js)
* [`src/utils/api/index.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/index.ts): This file includes functions that make HTTP requests to the middle-end and parse the responses.
* [`src/utils/api/datamanager.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/datamanager.ts): This file includes functions related to data manager that serve as the same purpose described above.
* [`src/utils/api/edithistory.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/edithistory.ts): This file includes functions related to edit history (i.e. undo and redo) that serve as the same purpose described above.

#### Middle-end (Golang)

* [`pkg/routes/routes.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/routes/routes.go): This file includes functions that the frontend use to transfer user requests and communicate with the backend (by calling backend functions).

## API List

#### Preparation
* PrepareDB(): prepare connections and statements when logging in
* GetDataSpreadList(): read request with username and find data from `userdata/username.dat`

#### Account
* POST `/login`
    * Data: `username`, `password`
* POST `/signup`
    * Data: `username`, `password`

#### Credentials
* GET `/credentials`
* POST `/addcredentials`
    * Data: 
* POST `/removecredentials`
    * Data: `id`

#### Dataspread
* GET `/dataspreadlist`
* POST `/adddataspread`
    * Data: `name`, `credentialsId`, `database`
* `/opendataspread?dataSpreadId={dataspread_id}`

#### Database
* GET `/databasenames`
    * Parameters: `credentialsId`
* GET `/tablenames`
    * Parameters: `dataSpreadId`
* GET `/sheetlist`
    * Parameters: `dataSpreadId`
* GET `/columnnames`
    * Parameters: `tableName`, `dataSpreadId`

## Function lists in Golang


Login()
SignUp()
GetCredentials()
AddCredentials()
RemoveCredentials()
GetDatabaseNames()
GetTableNames()
GetSheetList()
GetColumnNames()
AddDataSpread()
OpenDataSpread()
addSheet()
updateCursorCell()
getMetadata()
getAllData()
getStyles()
getRowRange()
updateCell()
updateRow()
insertRow()
deleteRows()
updateStyles()
moveRows()
sortRows()
swapRows()
insertColumn()
deleteColumns()


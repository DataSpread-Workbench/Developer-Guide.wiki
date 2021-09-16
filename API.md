<!--To be completed by Yunqian and James-->

## Introduction

This page describes how the frontend (React.js) uses the API to interact with the middle-end (Golang).

## File List

#### Frontend (React.js)
* [`src/utils/api/index.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/index.ts): This file includes functions that make HTTP requests to the middle-end and parse the responses.
* [`src/utils/api/datamanager.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/datamanager.ts): This file includes functions related to data manager that serve as the same purpose described above.
* [`src/utils/api/edithistory.ts`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api/edithistory.ts): This file includes functions related to edit history (i.e. undo and redo) that serve as the same purpose described above.

#### Middle-end (Golang)



## API List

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


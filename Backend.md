Welcome to the backend wiki! Here you will find all the available API calls.

> You can try all the calls from Postman, using the [collection](https://raw.githubusercontent.com/MarcOrfilaCarreras/duplicati-dashboard/docs/Postman%20Collections/Duplicati-dashboard.json) in this repository.

## Hosts

### /api/hosts/list

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/list'
```

#### Responses

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "8m339le6jac0": {
            "DateCreated": "Tue, 01 Nov 2022 18:31:54 GMT",
            "LastBackup": null,
            "Name": "test"
        }
    }
}
```
##### */api/hosts/list - Success*

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {}
}
```
##### */api/hosts/list - Error: database is empty*

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
##### */api/hosts/list - Error: database does not exist*

<br>

### /api/hosts/generate

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/generate'
```

#### Responses

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "8m339le6jac0",
        "Status": "Ok"
    }
}
```
##### */api/hosts/generate - Success*

<br>

### /api/hosts/add

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/add?id=8m339le6jac0&name=test'
```

#### Responses

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The host was added to the database",
        "Status": "Ok"
    }
}
```
##### */api/hosts/add - Success*

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The ID for the host already exists",
        "Status": "Bad"
    }
}
```
##### */api/hosts/add - Error: id is already exists*

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
##### */api/hosts/add - Error: database does not exist*

<br>

### /api/hosts/view

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/view?host=8m339le6jac0'
```

#### Responses

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "1": {
            "BackupCountList": 41,
            "DateCreated": "Tue, 01 Nov 2022 19:49:06 GMT",
            "Host": "8m339le6jac0",
            "KnownFileSize": 15.44,
            "LastBackup": "Tue, 01 Nov 2022 20:32:33 GMT",
            "Name": "test",
            "ParsedResult": "Success"
        }
    }
}
```
##### */api/hosts/view - Success: with data*

<br>

``` json
{
    "Data": {}
}
```
##### */api/hosts/view - Success: without data*

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {}
}
```
##### */api/hosts/view - Error: without id*

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
##### */api/hosts/view - Error: database does not exist*

<br>

### /api/hosts/delete

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/delete?host=8m339le6jac0'
```

#### Responses

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The host was deleted from the database",
        "Status": "Ok"
    }
}
```
##### */api/hosts/delete - Success*

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The host was not deleted from the database",
        "Status": "Bad"
    }
}
```
##### */api/hosts/delete - Error: host was not deleted because the id was not provided*

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
##### */api/hosts/delete - Error: database does not exist*

<br>

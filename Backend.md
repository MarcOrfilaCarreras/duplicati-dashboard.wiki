Welcome to the backend wiki! Here you will find all the available API calls.

> You can try all the calls from Postman, using the [collection](https://raw.githubusercontent.com/MarcOrfilaCarreras/duplicati-dashboard/docs/Postman%20Collections/Duplicati-dashboard.json) in this repository.

## Hosts

### /api/hosts/list

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/list'
```

<br>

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
<h5 style="font-style: italic;"> /api/hosts/list - Success </h5>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {}
}
```
<h5 style="font-style: italic;"> /api/hosts/list - Error: database is empty </h5>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<h5 style="font-style: italic;"> /api/hosts/list - Error: database does not exist </h5>

<br>

### /api/hosts/generate

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/generate'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "8m339le6jac0",
        "Status": "Ok"
    }
}
```
<h5 style="font-style: italic;"> /api/hosts/generate - Success <h5>

<br>

### /api/hosts/add

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/add?id=8m339le6jac0&name=test'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The host was added to the database",
        "Status": "Ok"
    }
}
```
<h5 style="font-style: italic;"> /api/hosts/add - Success </h5>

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
<h5 style="font-style: italic;"> /api/hosts/add - Error: id is already exists </h5>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<h5 style="font-style: italic;"> /api/hosts/add - Error: database does not exist </h5>

<br>

### /api/hosts/view

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/view?host=8m339le6jac0'
```

<br>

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
<h5 style="font-style: italic;"> /api/hosts/view - Success: with data </h5>

<br>

``` json
{
    "Data": {}
}
```
<h5 style="font-style: italic;"> /api/hosts/view - Success: without data </h5>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {}
}
```
<h5 style="font-style: italic;"> /api/hosts/view - Error: without id </h5>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<h5 style="font-style: italic;"> /api/hosts/view - Error: database does not exist </h5>

<br>

### /api/hosts/delete

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/hosts/delete?host=8m339le6jac0'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The host was deleted from the database",
        "Status": "Ok"
    }
}
```
<h5 style="font-style: italic;"> /api/hosts/delete - Success </h5>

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
<h5 style="font-style: italic;"> /api/hosts/delete - Error: host was not deleted because the id was not provided </h5>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<h5 style="font-style: italic;"> /api/hosts/delete - Error: database does not exist </h5>

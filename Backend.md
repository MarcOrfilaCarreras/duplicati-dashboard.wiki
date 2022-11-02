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
<p style="font-style: italic; font-size: 12px;"> /api/hosts/list - Success </p>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {}
}
```
<p style="font-style: italic; font-size: 12px;"> /api/hosts/list - Error: database is empty </p>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px;"> /api/hosts/list - Error: database does not exist </p>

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
<p style="font-style: italic; font-size: 12px;"> /api/hosts/generate - Success <p>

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
<p style="font-style: italic; font-size: 12px;"> /api/hosts/add - Success </p>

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
<p style="font-style: italic; font-size: 12px;"> /api/hosts/add - Error: id is already exists </p>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px;"> /api/hosts/add - Error: database does not exist </p>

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
<p style="font-style: italic; font-size: 12px;"> /api/hosts/view - Success: with data </p>

<br>

``` json
{
    "Data": {}
}
```
<p style="font-style: italic; font-size: 12px;"> /api/hosts/view - Success: without data </p>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {}
}
```
<p style="font-style: italic; font-size: 12px;"> /api/hosts/view - Error: without id </p>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px;"> /api/hosts/view - Error: database does not exist </p>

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

[^1]: This is the first footnote.

<p style="font-style: italic; font-size: 12px;"> /api/hosts/delete - Success </p>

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
<p style="font-style: italic; font-size: 12px;"> /api/hosts/delete - Error: host was not deleted because the id was not provided </p>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px; font-size: 12px;"> /api/hosts/delete - Error: database does not exist </p>

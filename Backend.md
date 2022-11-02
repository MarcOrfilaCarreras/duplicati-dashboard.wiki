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
<p style="font-style: italic; font-size: 12px;"> /api/hosts/view - Error: without an id </p>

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

## Tasks

### /api/tasks/list

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/tasks/list'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "1": {
            "BackupCountList": 39,
            "DateCreated": "Tue, 01 Nov 2022 19:44:22 GMT",
            "Host": "8m339le6jac0",
            "KnownFileSize": 15.37,
            "LastBackup": "Tue, 01 Nov 2022 19:44:58 GMT",
            "Name": "test",
            "ParsedResult": "Success"
        },
        "2": {
            "BackupCountList": 25,
            "DateCreated": "Tue, 01 Nov 2022 19:44:22 GMT",
            "Host": "8m339le6jac0",
            "KnownFileSize": 15.37,
            "LastBackup": "Tue, 01 Nov 2022 19:44:58 GMT",
            "Name": "example",
            "ParsedResult": "Success"
        }
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/tasks/list - Success </p>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {}
}
```
<p style="font-style: italic; font-size: 12px;"> /api/tasks/list - Success: database is empty </p>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px; font-size: 12px;"> /api/tasks/list - Error: database does not exist </p>

<br>

### /api/tasks/view

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/tasks/view?host=8m339le6jac0'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "1": {
            "BackupCountList": 39,
            "DateCreated": "Tue, 01 Nov 2022 19:44:22 GMT",
            "Host": "8m339le6jac0",
            "KnownFileSize": 15.37,
            "LastBackup": "Tue, 01 Nov 2022 19:44:58 GMT",
            "Name": "test",
            "ParsedResult": "Success"
        }
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/tasks/list - Success </p>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {}
}
```
<p style="font-style: italic; font-size: 12px;"> /api/tasks/list - Error: without an id </p>

<br>

``` json
{
    "Data": {}
}
```
<p style="font-style: italic; font-size: 12px;"> /api/tasks/list - Error: with the wrong id </p>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px; font-size: 12px;"> /api/tasks/list - Error: database does not exist </p>


### /api/tasks/add

To test this call, run the following command:

``` bash
curl --location --request POST 'http://127.0.0.1:9008/api/tasks/add?host=8m339le6jac0' \
--header 'Content-Type: application/json' \
--data-raw '<here-goes-your-data>'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The task was added to the database",
        "Status": "Ok"
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/tasks/add - Success: the task was added </p>

<br>

``` json
{
    "Data": {
        "Result": "The task was updated in the database",
        "Status": "Ok"
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/tasks/add - Success: the task was updated </p>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "There was an error when connecting to the database",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px;"> /api/tasks/list - Error: with an empty JSON </p>

<br>

``` html
<!doctype html>
<html lang=en>
    <title>400 Bad Request</title>
    <h1>Bad Request</h1>
    <p>The browser (or proxy) sent a request that this server could not understand.</p>
```
<p style="font-style: italic; font-size: 12px;"> /api/tasks/add - Error: without data </p>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px; font-size: 12px;"> /api/tasks/list - Error: database does not exist </p>

<br>

### /api/tasks/delete

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/tasks/delete?id=1'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The task was deleted from the database",
        "Status": "Ok"
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/tasks/delete - Success </p>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The task was not deleted from the database",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px;"> /api/tasks/delete - Error: without an id</p>

<br>

``` json
{
    "Data": {
        "Result": "The task was not deleted from the database",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px;"> /api/tasks/delete - Error: with a wrong id</p>

<br>

``` json
{
    "Data": {
        "Result": "The database did not exist",
        "Status": "Bad"
    }
}
```
<p style="font-style: italic; font-size: 12px; font-size: 12px;"> /api/tasks/list - Error: database does not exist </p>

## Database

### /api/database/settings/view

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/database/settings/view'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "settings": {
        "database": "{{database}}",
        "host": "{{host}}",
        "password": "{{password}}",
        "user": "{{user}}"
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/database/settings/view - Success </p>

<br>

### /api/database/settings/modify

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/database/settings/modify?host=127.0.0.1&database=test_user&user=test_user&password=abcd1234'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The settings have been modified",
        "Status": "Ok"
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/database/settings/modify - Success </p>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "The settings have not been modified because one or more arguments where null",
        "Status": "Bad"
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/database/settings/modify - Error: one or more arguments were null </p>

<br>


### /api/database/check

To test this call, run the following command:

``` bash
curl --location --request GET 'http://127.0.0.1:9008/api/database/check'
```

<br>

If this call is successful, the result will be as follows:

``` json
{
    "Data": {
        "Results": {
            "Hosts": "The database did not exist but has been created and is empty",
            "Tasks": "The database did not exist but has been created and is empty"
        },
        "Status": "Ok"
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/database/check - Success: the databases were created </p>

<br>

``` json
{
    "Data": {
        "Results": {
            "Hosts": "The database exists but is empty",
            "Tasks": "The database exists but is empty"
        },
        "Status": "Ok"
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/database/check - Success: the databases exist but were empty </p>

<br>

If this call is not successful, the result will be as follows:

``` json
{
    "Data": {
        "Result": "There was an error when connecting to the database",
        "Status": "Bad"
    }
}
```

<p style="font-style: italic; font-size: 12px;"> /api/database/check - Error: could not connect with the server </p>
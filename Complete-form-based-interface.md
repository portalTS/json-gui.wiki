To add a complete form-base frame interface to your web application, you only have to add the ```json-gui``` tag to your HTML template

```
<json-gui data="data"></json-gui>
```

The tag needs a single attribute named ```data```.

The following listing shows the controller in which the data object is extracted from the json file.
```
$.getJSON("url_to_json_file", function(data) {
            $scope.data = data;
        });
```

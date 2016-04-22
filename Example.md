The example provided in the following can be also downloaded with the library: the main files are three:
- the json files defining the form, provided at ```json/wrf-arw.json```
- the main html file, provided at ```index.html```
- the main controller, provided at ```js/mainController.js```

The following listing contains the json file content: 
```json
{
  "name": "Wrf-arw",
  "dbName": "wrf_arw",
  "type": "Meteo",
  "parametersCategories": [
      {"name":"Domain", "value":1},
      {"name":"Time Control", "value":2},
      {"name":"Run Option", "value":3},
      {"name":"Physics Option", "value":4},
      {"name":"Diffusion and Dynamic Options", "value":5},
      {"name":"Submit", "value":6}
  ],
  "parameters": [
    {
        "parameterType":"float",
        "value":54,
        "displayName":"Grid Spacing",
        "dbName": "grid_spacing",
        "dependencies":["parental_grid_ratio"],
        "computedResult":"return parameter.value*3;",
        "parameterCategory":3,
        "isValid" : "if(parameter.value<dependencies['parental_grid_ratio'].value){isValid.valid= false; isValid.message=parameter.displayName+' must be greater than '+dependencies['parental_grid_ratio'].displayName;}"
    },
    { "parameterType":"datetime",
      "value":"Mon Oct 26 2015 00:00:00 GMT+0100 (CET)",
      "displayName":"Start time",
      "dbName": "start_time",
      "dependencies":["end_time"],
      "parameterCategory":2,
      "hasDate": true,
      "hasTime":true,
      "computedResult":"return parameter.value;",
      "isValid" :"if(dependencies['end_time'].value<parameter.value){isValid.valid= false; isValid.message = parameter.displayName + ' must be earlier than '+dependencies['end_time'].displayName;}"
    },
      {
        "parameterType":"datetime",
        "value":"Mon Oct 26 2015 00:00:00 GMT+0100 (CET)",
        "displayName":"End time",
        "dbName": "end_time",
        "dependencies":["start_time"],
        "parameterCategory":2,
        "hasDate": true,
        "hasTime":true,
        "computedResult":"return parameter.value;",
        "isValid" : "if(dependencies['start_time'].value>parameter.value){isValid.valid= false; isValid.message = parameter.displayName + ' must be greater than '+dependencies['start_time'].displayName;}"
    },
    {
        "parameterType":"integer",
        "value":18,
        "displayName":"Parental Grid Ratio",
        "dbName": "parental_grid_ratio",
        "parameterCategory":4,
        "dependencies":["grid_spacing"],
        "computedResult":"return parseInt(parameter.value)+dependencies['grid_spacing'].value;",
        "isValid":"if(parameter.value<10) {isValid.valid= false; isValid.message=parameter.displayName+' must be bigger then 9';} "
    },
    {
        "parameterType":"select",
        "value":1,
        "displayName":"Physics",
        "dbName": "physics",
        "parameterCategory":4,
        "values": [{"name":"Option 1", "value":0}, {"name":"Option 2", "value":1}],
        "dependencies":[],
        "computedResult":"return parameter.value",
        "isValid":"if(parameter.value==0){isValid.valid=false; isValid.message='Select a value'}"
    },
    {
        "parameterType":"domains",
        "center": {"lat":44.496,"long":8.9209},
        "mapZoom":8,
        "parameterCategory":1,
        "value":{
          "wrfdomains0": {
            "southWest": {"lat":43.496, "long":8.0209},
            "northEast": {"lat":46.496, "long":10.0209}
          },
          "wrfdomains1": {
            "southWest":{"lat":43.996, "long":8.6209},
            "northEast":{"lat":45.496, "long":9.8209}
          },
          "wrfdomains2": {
            "southWest":{"lat":44.796, "long":9.2209},
            "northEast":{"lat":45.096, "long":9.5209}
          }
        } ,
        "displayName":"Domains",
        "dbName": "wrfdomains",
        "dependencies":[],
        "parameterCategory":1,
        "onlyNested":true,
        "maxDomains":4,
        "computedResult":"var val = parameter.value; var keys =Object.keys(val);var retString = '';for(var i=1;i<=keys.length;i++){retString+='Domain number'+i+' - South-West: ('+val[keys[i-1]].southWest.lat+', '+val[keys[i-1]].southWest.long+') North-East: ('+val[keys[i-1]].northEast.lat+', '+val[keys[i-1]].northEast.long+')';}return retString;",
        "isValid":""
    },
     {
        "parameterType":"text",
        "value":"Prova",
        "displayName":"Description",
        "parameterCategory":6,
        "dbName": "description",
        "dependencies":[],
        "computedResult":"return parameter.value;",
        "isValid":""
    },
     {
       "parameterType":"fileupload",
        "value":[],
        "displayName":"Upload namelist",
        "dbName": "upload",
        "parameterCategory":5,
        "dependencies":[],
        "computedResult":"return parameter.value;",
        "isValid":"",
        "maxSize":"3MB",
        "maxUpload":5,
        "minUpload":1,
        "allowedExtensions": "txt"
     }

    ]


}

```

As you can see, for instance, in the two ```datetime``` parameters, named *start_time* and *end_time*, is simply defined a validation to ensure that the *end_time* value is greater than the *start_time* value. Through the whole file, several static and dynamic validation checks are defined, showing how easy it is.

Finally, it is worth noting that, for each parameter, the ```value``` property always contains the current value edited by the user.

The template file is very clean and simple:

```html
<html ng-app="app">
    <head>
        <script src="bower_components/angular/angular.min.js"></script>
        <script src="bower_components/jquery/dist/jquery.min.js"></script>

        <!-- DEPENDENCIE FOR FILEUPLOAD  -->
        <script src="bower_components/ng-file-upload/ng-file-upload.js"></script>

        <!-- DEPENDENCIE FOR DATES -->
        <script src="bower_components/moment/min/moment.min.js"></script>

        <!-- DEPENDENCIE FOR DOMAINS. ADD YOUR API-KEY -->
        <script type="text/javascript" src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&libraries=drawing"></script>

        <!-- BOOTSTRAP DEPENDENCIES -->
        <script type="text/javascript" src="bower_components/bootstrap/dist/js/bootstrap.min.js"></script>
        <link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap.css"/>

        <!-- LIB DEPENDENCIES -->
        <script src="dist/json-gui.js"></script>
        <link rel="stylesheet" href="dist/json-gui.css"/>

        <script src="js/mainController.js"></script>

    </head>
    <body>
        <div ng-controller="modelController">
            <json-gui data="data"></json-gui>
            <div class="row">
                <div class="col-xs-4 col-xs-offset-4  col-md-2 col-md-offset-5">
                    <button ng-click="getAllResults()" class="btn btn-success">Save configuration</button>
                </div>
            </div>
        </div>
    </body>
</html>
```
Finally, the controller: 
```javascript
var app = angular.module('app', ['json-gui']).config(function(){
});
app.run(function(){

})


app.controller('modelController', function($scope, $timeout) {
    $scope.parseModelFromJson = function(url) {
        $.getJSON(url, function(data) {
            $scope.data = data;
            console.log($scope.data);
        });
    }
    $scope.data = $scope.parseModelFromJson("/json/wrf-arw.json");

    $scope.getAllResults = function(){
      $scope.results =  $scope.data.getComputedResults();
      console.log($scope.results);
    }
});

```
In the controller, we define an AngularJS module, passing to it the ```json-gui``` module as a dependencie.
Then, we define to functions: 
the first is used - right below its definition - in order to retrieve data from the json file;
the second, instead, is used - when the user clicks on the button defined in the template - to collect the computed results object from the form.
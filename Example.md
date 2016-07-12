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
        "required": true,
        "description": "The dimension of the grid in the domains",
        "editable": false,
        "dependencies":["parental_grid_ratio"],
        "computedResult":"return parameter.value*3;",
        "parameterCategory":3,
        "isValid" : "if(parameter.value<dependencies['parental_grid_ratio'].value){isValid.valid= false; isValid.message=parameter.displayName+' must be greater than '+dependencies['parental_grid_ratio'].displayName;}"
    },
    { "parameterType":"datetime",
      "value":null,
      "required": true,
      "editable": false,
      "displayName":"Start time",
      "description": "Start date for the experiment",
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
        "description": "End date for the experiment",
        "required": false,
        "editable": false,
        "parameterCategory":2,
        "hasDate": true,
        "hasTime":true,
        "computedResult":"return parameter.value;",
        "isValid" : "if(dependencies['start_time'].value>parameter.value){isValid.valid= false; isValid.message = parameter.displayName + ' must be greater than '+dependencies['start_time'].displayName;}"
    },
    {
        "parameterType":"integer",
        "value":18,
        "required": true,
        "editable": false,
        "displayName":"Parental Grid Ratio",
        "description": "Insert a description for your configuration",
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
        "description": "Insert a description for your configuration",
        "editable": false,
        "dbName": "physics",
        "parameterCategory":4,
        "values": [{"name":"Option 1", "value":0}, {"name":"Option 2", "value":1}],
        "dependencies":[],
        "computedResult":"return parameter.value",
        "isValid":"if(parameter.value==0){isValid.valid=false; isValid.message='Select a value'}"
    },
    {
        "parameterType":"domains",
        "description": "The geographical place in which run your experiment",
        "center": {"lat":44.496,"long":8.9209},
        "mapZoom":8,
        "parameterCategory":1,
        "value":{
          "domains": [
          {
            "id": 32569,
            "southWest": {"lat":43.496, "long":8.0209},
            "northEast": {"lat":46.496, "long":10.0209}
          },
          {
            "id": 32570,
            "southWest":{"lat":43.996, "long":8.6209},
            "northEast":{"lat":45.496, "long":9.8209}
          },
          {
            "id": 32571,
            "southWest":{"lat":44.796, "long":9.2209},
            "northEast":{"lat":45.096, "long":9.5209}
          }
        ],
        "markers": [
            {"lat":44.42593442145313, "long":8.914546966552734, "id": 234567}
         ]
        } ,
        "displayName": "Domains",
        "dbName": "wrfdomains",
        "dependencies": [],
        "editable": false,
        "parameterCategory": 1,
        "onlyNested": true,
        "allowMarkersOutDomains": false,
        "maxDomains": 2,
        "maxMarkers": 2,
        "required": {"markers":false, "domains":true},
        "drawDomains": true,
        "drawMarkers": true,
        "computedResult": "var val = parameter.value.domains;var retString = '';for(var i=1;i<=val.length;i++){retString+='Domain number'+i+' - South-West: ('+val[i-1].southWest.lat+', '+val[i-1].southWest.long+') North-East: ('+val[i-1].northEast.lat+', '+val[i-1].northEast.long+')';}return retString;",
        "isValid": "if(parameter.value.domains.length==4) isValid.valid=false; isValid.message = 'Length must be different from 4';"
    },
      {
            "parameterType":"domains",
            "center": {"lat":45.496,"long":8.9209},
            "mapZoom":8,
            "parameterCategory":1,
            "value":{
              "domains": [
              {
                "id": 32569,
                "southWest": {"lat":45.496, "long":8.0209},
                "northEast": {"lat":46.496, "long":10.0209}
              },
              {
                "id": 32571,
                "southWest":{"lat":44.796, "long":9.2209},
                "northEast":{"lat":45.096, "long":9.5209}
              }
            ],
            "markers": [
                {"lat":44.42593442145313, "long":8.954546966552734, "id": 234567},
                {"lat":46.42593442145313, "long":8.954546966552734, "id": 234568},
                {"lat":44.9570, "long":9.4373, "id": 234569}
             ]
            } ,
            "displayName": "Domains",
            "dbName": "otherdomains",
            "description": "The geographical place in which run your experiment 2",
            "dependencies": [],
            "required": {"markers":true, "domains":false},
            "editable": false,
            "parameterCategory": 1,
            "onlyNested": false,
            "allowMarkersOutDomains": false,
            "maxDomains": 3,
            "maxMarkers": 3,
            "drawDomains": true,
            "drawMarkers": true,
            "computedResult": "var val = parameter.value.domains;var retString = '';for(var i=1;i<=val.length;i++){retString+='Domain number'+i+' - South-West: ('+val[i-1].southWest.lat+', '+val[i-1].southWest.long+') North-East: ('+val[i-1].northEast.lat+', '+val[i-1].northEast.long+')';}return retString;",
            "isValid": "if(parameter.value.domains.length==4) isValid.valid=false; isValid.message = 'Length must be different from 4';"
        },
     {
        "parameterType":"text",
        "value":"Prova",
        "displayName":"Description",
        "parameterCategory":6,
        "dbName": "description",
        "dependencies":[],
        "editable": false,
        "required": true,
        "description": "Insert a description for your configuration",
        "computedResult":"return parameter.value;",
        "isValid":""
    },
     {
       "parameterType":"fileupload",
        "value":[
          {
            "fileName": "composer.json",
            "data":"data:application/json;base64,ewogICAgInJlcXVpcmUiOiB7CiAgICAgICAgInNsaW0vc2xpbSI6ICIyLioiLAogICAgICAgICJqNG1pZS9pZGlvcm0iOiAiMS41LjEiLAogICAgICAgICJnaW5xL2dpbnEiOiAiMC4yLjIiLAogICAgICAgICJmbHluc2FybXkvc2xpbS1tb25vbG9nIjogIjEuMC4wIiwKICAgICAgICAianVzdGlucmFpbmJvdy9qc29uLXNjaGVtYSI6ICJ+MS4zIgogICAgfSwKICAgICJhdXRvbG9hZCI6IHsKICAgICAgICAicHNyLTQiOiB7CiAgICAgICAgICAgICJNeVxcIjogImNsYXNzZXMvIgogICAgICAgIH0KICAgIH0KfQo="
          }
        ],
        "displayName":"Upload namelist",
        "dbName": "upload",
        "parameterCategory":5,
        "editable": false,
        "description": "this is the key setup to define a two-way nested (or one-way nested) run. When feedback is on, the values of the coarse domain are overwritten by the values of the variables (average of cell values for mass points, and average of the cell-face values for horizontal momentum points) in the nest at the coincident points. For masked fields, only the single point value at the collocating points is fed back. If the parent_grid_ratio is even, an arbitrary choice of  the southwest corner point value is used for feedback. This is the reason it is better to use an odd parent_grid_ratio with this option. When feedback is off , it is equivalent to a one-way nested run, since nest results are not reflected in the parent domain.",
        "dependencies":[],
        "computedResult":"return parameter.value;",
        "isValid":"",
        "maxSize":"3MB",
        "maxUpload":5,
        "minUpload":1,
        "allowedExtensions": ""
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
As an alternative of using the whole form interface, the developer can define single standalone input components, adding personalized validation and constraints.
Each component expects 2 attributes to be defined:
- ```parameter```: an object containing the parameter description
- ```dependencies```: an array containing the names of the parameters against which the current one is validated.

The following listing describes the basic structure for these two objects:
```javascript
 parameter: {
        value:{type: "parameterType"},
        displayName: {type:"string"},
        dbName: {type:"string"},
        isValid: {type: "string"}
 }
 dependencies: [ {type:"string"}, ... ]
```

As for the ```parameter``` object, the ```displayName``` property is the named displayed in the interface, while ```dbName``` is the name used to address the parameter and must be unique (it is like an 'id'). The ```value``` property always contains the current value of the parameter and its type depends on the parameter type.
The ```isValid``` property is a string containing a function definition and is used to validate the parameter value against the values of the dependencies defined in the ```dependencies``` array.

In the example shown in the following listings, it is assumed the existence of a parameter named ```my_father_age```

Template: 
```html
  <integer parameter="par" dependencies="dep"></integer>
```
Controller:

```javascript
$scope.par = {
               value: 14,
               displayName: "Age",
               dbName: "my_age",
               isValid: "if(parameter.value>=dependencies['my_father_age'].value) {         "+
                        "     isValid.valid = false;                                        "+
                        "     isValid.message = parameter.displayName + 'must be lower than'"+
                        "                       + dependencies['my_father_age'].value; }    "
           };
$scope.dep = ["my_father_age"]
```
Two things have to be notice in the shown example: the first is that the property used for addressing the dependencies is always ```db_name```; the second is that the ```isValid``` property contains a function body in which an ```isValid``` object is defined with the following structure

```javascript
isValid: {
            valid: {type: "boolean"},
            message: {type: "string"}
}
```
This object always contains the status of the parameter: in particular the ```valid``` property is the boolean that indicates the current validity of the parameter, while ```message``` contains an error message to be shown.

In the example above, the ```my_age``` parameter is invalid if its value is greater than the value of ```my_father_age``` and a proper message is shown to the user. 

At the time of writing, 7 basic components are developed
- integer 
- float
- datetime
- text-parameter
- select-parameter
- domains
- fileupload

Each input type has already defined its own validation:
this means that, for example, if a user tries to write a non-integer input, the interface will raise an error.
Besides this basic type validation, also more specialized checks are provided for specific components: these will be described in details in each component section.

#### Advanced

Moreover some component types expect their ```parameter``` input to be specialized, depending on the component type.
In the following, the specialized input is described for each component type.

##### ```select``` component
The select component does not have specialized properties, but the ```value``` property is expected to be structured like this
```javascript
 parameter: {
        value:  [
                  {
                    name: {type:"string"},   
                    value: {type:"integer"}
                  },
                  ...
                ]
        ...
 }
```
In particular, the expected value is an array of object, each of which defines a select option, with its value and name to be displayed.

##### ```datetime``` component

The ```datetime``` component ```parameter``` attribute has two more properties:
```javascript
 parameter: {
        ...
        hasDate: {type: "boolean"},
        hasTime: {type: "boolean"}
 }
```
The ```hasDate``` and ```hasTime``` boolean properties are used to discriminate from three input types: date, time and datetime.

Moreover the ```value``` property is expected to be the Javascript Date object.

##### ```domains``` component

The ```domains``` component is useful to draw and refer to rectangle domains on a map. A *domain* is a selection of a geographical area on a map.
Its ```parameter``` attribute has four more properties:
```javascript
 parameter: {
        ...
        center: {type: "LatLong"},
        mapZoom: {type: "integer"},
        onlyNested: {type: "boolean"},
        maxDomains: {type: "integer"}
 }
```
where the ```LatLong``` type is defined as follows:
```javascript
LatLong: {
            lat: {type:"float"},
            long: {type:"float"}
}
```
The ```center``` property defines the Geographical point to which the map is centered in initialization;
the ```mapZoom``` property defines the initial zoom for the map;
the ```onlyNested``` boolean property indicates if the user is forced to draw only nested domains or not;
while the ```maxDomains``` value indicates the maximum number of domains the user can draw.

Moreover, the ```value``` property is expected to be structured as follows:

```javascript
value: {
         PAR_DB_NAME0:{type: "LatLong"},
         PAR_DB_NAME1:{type: "LatLong"},
         ...
}
```
where each property defines a domain and PAR_DB_NAME must match the parameter ```db_name``` property.

The component comes with some internal validations:
- if ```onlyNested``` property is true, then it is not allowed for the user to draw a domains external with respect another
- the user is not allowed to draw a domain if the maximum number of possible domains is reached


##### ```fileupload``` component

The ```file``` component lets the user upload one or more files.
Its ```parameter``` attribute has four more properties:
```javascript
 parameter: {
        ...
        maxSize: {type: "String"},
        allowedExtensions: {type: "string| array of strings"},
        minUpload: {type: "integer"},
        maxUpload: {type: "integer"},
 }
```
The ```maxSize``` property is a string defining the maximum size for a single uploaded file.
This string can contain a simple number - and in that case the measure unit is byte -, but can also contain one measure unit among "kB", "MB" and "GB".
The ```allowedExtensions``` property is useful to restrict the allowed extensions of the files that can be uploaded.
This property can have two different types:
- string, for example "jpeg", to indicate a single allowed extension
- array of strings, for example ["jpeg", "png"], to allow more than one extension

The other two properties indicate respectively the minimum and the maximum number of files that can be uploaded in the input.

Moreover the ```value``` property is an array of strings containing the base64 of the uploaded files.

Finally, the component has also some internal validation:
- for each uploaded file is checked whether its size exceeds the limit
- an error message is raised if the number of uploaded files is not within the allowed range.

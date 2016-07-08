As an alternative of using the whole form interface, the developer can define single standalone input components, adding personalized validation and constraints.
Each component expects 3 attributes to be defined:
- ```parameter```: an object containing the parameter description
- ```dependencies```: an array containing the names of the parameters against which the current one is validated.
- ```validation``` [optional]: a boolean that indicates if the field should be validated.
The following listing describes the basic structure for these two objects:
```javascript
 parameter: {
        value:{type: "parameterType"},
        displayName: {type:"string"},
        dbName: {type:"string"},
        isValid: {type: "string"},
        disabled: {type: "boolean"}, 
        required: {type: "boolean"},
        description: {type: "string"}
 }
 dependencies: [ {type: "string"}, ... ]
```

As for the ```parameter``` object, the ```displayName``` property is the named displayed in the interface, while ```dbName``` is the name used to address the parameter and must be unique (it is like an 'id'). 

The ```value``` property always contains the current value of the parameter and its type depends on the parameter type.

The ```isValid``` property is a string containing a function definition and is used to validate the parameter value against the values of the dependencies defined in the ```dependencies``` array.

Moreover, the ```disabled``` property establishes if the input field can be editable by the user or can only be read.

The ```description``` property, instead, can contain a hint or a suggestion for the parameter, that will be properly shown by the interface.
 
Finally, the ```required``` property is a boolean that defines whether the field is required: if it is true, it enforces the validation against an empty value. 

It is worth noting, that for the ```select``` and ```fileupload``` types, this property is not required: for the first, is not required because a value is always selected, while, for the second, the validation is enforced by two properties ```minUpload``` and ```maxUpload``` (see the ```fileupload``` section for details).

As for the ```domains``` type, instead, the ```required``` property is not a boolean but an object containing two properties:

```javascript
 parameter: {
        ...
        parameterType:"domains",
        required: {
                    markers: {type:"boolean"},
                    domains: {type:"boolean"},
        }
        ...
 }
```
These two properties define the ```required``` property for each one of the two possible inputs for the ```domains``` parameter.

In the example shown in the following listings, it is assumed the existence of a parameter named ```my_father_age```

Template: 
```html
  <integer json-input parameter="par" dependencies="dep"></integer>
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
The select component have a specialized property named ```values```, which is structured like this, and defines the possible values of the component:
```javascript
 parameter: {
        values:  [
                  {
                    name: {type:"string"},   
                    value: {type:"integer"}
                  },
                  ...
                ]
        ...
 }
```
Moreover the ```value``` property is an integer which correspond to the property with the same name of the ```values``` array.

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
However, despite its name, the component also allows the user to add markers - single geographical points - on the map.

Its ```parameter``` attribute has some more properties, described below:
```javascript
 parameter: {
        ...
        center: {
                   lat: {type:"float"},
                   long: {type:"float"}
        },
        mapZoom: {type: "integer"},
        onlyNested: {type: "boolean"},
        allowMarkersOutDomains: {type: "boolean"},
        maxDomains: {type: "integer"},
        maxMarkers: {type: "integer"},
        drawDomains: {type: "boolean"},
        drawMarkers: {type: "boolean"}
 }
```
where the ```LatLong``` type is defined as follows:
```javascript

```
The ```center``` property defines the Geographical point to which the map is centered in initialization;
the ```mapZoom``` property defines the initial zoom for the map;
the ```onlyNested``` boolean property indicates if the user is forced to draw only nested domains or not;
the ```allowMarkersOutDomains``` property sets the possibility to draw markers out of a domain; if this property is set to false while ```onlyNested``` is true, the user will not be able to draw any marker external to the outer domain; on the contrary, if ```onlyNested``` property is set to false, the user will not be able to draw markers external to any domain.
the ```maxDomains``` value indicates the maximum number of domains the user can draw,
in the same way, the ```maxMarkers``` indicates the maximum number of domains the user can add,
while the last two boolean properties, ```drawDomains``` and ```drawMarkers```, establish if the user can draw, respectively, domains and markers on the map.

Moreover, the ```value``` property is expected to be an object with two properties: ```domains``` and ```markers```, each of which is an array: the former contains objects of type *Domains*, while the latter contains *LatLong* objects, as can be seen in the following listing.

```javascript
value: {
         domains: [{type: "Domains"}, ...],
         markers: [{type: "LatLong"}, ...]
         ...
}
...

Domains: {
           id: {type: "integer"},
           southWest: {
                          lat: {type:"float"},
                          long: {type:"float"}
           },
           northEast: {
                          lat: {type:"float"},
                          long: {type:"float"}
           },
}

LatLong: {
            id: {type: "integer"}, 
            lat: {type:"float"},
            long: {type:"float"}
}
```
where the *southWest* and the *northEast* properties of the *Domains* object represent the two opposite vertices of the rectangle domain.
One thing to be noticed is that each object inside the two arrays must have an ```id``` property, and its value must be unique inside the array. 

Finally, the component comes with some internal validations:
- if the ```onlyNested``` property is true, then it is not allowed for the user to draw a domains external with respect another
- the user is not allowed to draw a domain if the maximum number of possible domains is reached
- in the same way, the user is not allowed to draw a marker if the maximum number of possible markers is reached
- if the ```drawDomains``` property is false, the user can not draw any domain
- similarly, if the ```drawMarkers``` property is false, the user can not draw any marker


##### ```fileupload``` component

The ```file``` component lets the user upload one or more files.
Its ```parameter``` attribute has four more properties:
```javascript
 parameter: {
        ...
        maxSize: {type: "string"},
        allowedExtensions: {type: "string| array of strings"},
        minUpload: {type: "integer"},
        maxUpload: {type: "integer"}
 }
```
The ```maxSize``` property is a string defining the maximum size for a single uploaded file.
This string can contain a simple number - and in that case the measure unit is byte -, but can also contain one measure unit among "kB", "MB" and "GB".
The ```allowedExtensions``` property is useful to restrict the allowed extensions of the files that can be uploaded.
This property can have two different types:
- string, for example "jpeg", to indicate a single allowed extension
- array of strings, for example ["jpeg", "png"], to allow more than one extension

The other two properties indicate respectively the minimum and the maximum number of files that can be uploaded in the input.

Moreover the ```value``` property is an array with the following structure:
```javascript
 value: {
        data: {type: "base64 string"},
        fileName: {type: "string"}
 }
```
in which the ```fileName``` property contains the name of the uploaded file, while the ```data``` property contains the file data in the base64 format.

Finally, the component has also some internal validation:
- for each uploaded file is checked whether its size exceeds the limit
- an error message is raised if the number of uploaded files is not within the allowed range.
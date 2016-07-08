To add a complete form-base frame interface to your web application, you only have to add the ```json-gui``` tag to your HTML template

```html
<json-gui data="data" values="values" options="options"></json-gui>
```

The tag needs an attribute named ```data``` (Json-schema id: "/Data").
The ```values``` (Json-schema id: "/Values") attribute, on the contrary, is optional and contains the current values of the parameters composing the form interface; also the  ```options``` (Json-schema id: "/Options") attribute is optional, and is structured as follows:
```javascript
{
  viewOffset: {type: "number"} 
}

```

Where the ```viewOffset``` attribute, is useful in order to indicate a possible vertical offset of the view with respect the browser page (e.g. a fixed header: in this case, the value of the attribute should be equal to the header height).

While the ```data``` object defines the structure of the interface (the name of the form and other metadata) and its parameters (with their default values),  ```values``` simply defines their current values, and is the object that should be modified when a configuration of the form is saved.

When the ```json-gui``` module is load, the default value of each parameter is set, but, if a value for that parameter is present in the ```values``` array, the previously set default value is overridden with this new value.

The following listing shows the controller in which the data object is extracted from the json file.
```javascript
$.getJSON("url_to_json_file", function(data) {
            $scope.data = data;
        });
```


The expected ```data```  object has the following structure:

```javascript
{
  name: {type: "string"} ,
  dbName: {type: "string"} ,
  parametersCategories: [
      { 
         name:{type: "string"},
         value:{type: "integer"}
      },
      ...
  ],
  parameters: [{type: "parameter"}, {type: "parameter"}, ...]
}
```

while the values object has the following structure:

```javascript
[
    {
        value:{type: "parameterType"},
        dbName:{type: "string"},
        parameterType:{type: "string"}
    }
]
```

where the ```parameters``` array contains a list of parameters basically structured as described in the project Wiki home page.
Regarding the ```values``` object:
- the ```value``` property contains the actual value for each parameter
- the ```dbName``` property contains the name of the parameter used to uniquely identify the parameter
- the ```parameterType``` property indicates the type of the parameter, and helps the developer to handle the ```value``` property.

Regarding the ```data``` object:
- the ```parametersCategories``` property is an array defining categories for the form parameters.
This allows the interface to cluster the parameters into different categories, whose name is defined in the ```name``` property of each category definition.

- the ```value``` property, that must be unique inside the ```parametersCategories``` array, is used to link each parameter to the belonging category.

In fact, the parameter object expected by the ```json-gui``` component, is slightly different to the one defined in in the project Wiki home page, as shown in the following listing.
```javascript
 parameter: {
        value: {type: "parameterType"},
        displayName: {type:"string"},
        dbName: {type:"string"},
        isValid: {type: "string"},
        parameterType: {type: "enum('float', 'integer', 'text', 'datetime', 'domains', 'select', 'fileupload')"},
        parameterCategory: {type: "integer"},
        computedResult: {type: "string"},
        dependencies: [{type:"string"}, ...],
        required: {type: "boolean"},
        disabled: {type: "boolean"},
        description: {type: "string"}
 }
```

The first thing to notice is that the ```dependencies``` array is no more separated (as is for the single components), but is inserted as a property of the parameter object.
Moreover, the expected object has some more properties with respect to the one expected by the single components:
- ```parameterType``` indicates the type of the parameter, and can have a value among only seven.
- ```parameterCategory``` indicates to which category the parameter belongs, and must match the value of one category in the ```parametersCategories``` array.
- ```computedResult``` is a string containing a function body, in which the developer can define a final computation for the parameter value, that will be used when saving the configuration. Inside this body, as it is in the ```isValid``` property, the user can refer to the ```parameter``` object and the ```dependencies``` array.

The example in the following listing refers to a *my_age* parameter that is dependent to a *my_father_age* one.
```javascript
{
   ...
   dbName: "my_age",
   dependencies: ["my_father_age"],
   computedResult: "return dependencies['my_father_age'].value - parameter.value"
}

```

### Save Configuration

Finally, inside the object passed to the ```json-gui``` tag, a new property is defined: 
```saveConfiguration```. This property will contain a function that can be called to retrieve (and then maybe save) the final values of all parameters inside the form, calculated with their own ```computedResult``` property. 
This function will return an array structured as follows: 

```javascript
[
  {
    dbName: {type:"string"},
    parameterType: {type: "enum('float', 'integer', 'text', 'datetime', 'domains', 'select', 'fileupload')"},
    value: {type:"depends on parameterType"}
  }
]
```
where ```name``` contains the ```dbName``` of the parameter, and the type of the ```value``` property mirrors the parameterType value.

It is worth noting that if there is some input that violates the validation checks, this function will return an undefined value.


A complete example, that is also included in the project, is given [here]().
In particular, the ```index.html``` file represents the template, while in the controller, inside the ```js/mainController.js``` file, the ```json/wrf-arw.json``` file is parsed.

To add a complete form-base frame interface to your web application, you only have to add the ```json-gui``` tag to your HTML template

```html
<json-gui data="data"></json-gui>
```

The tag needs a single attribute named ```data```.

The following listing shows the controller in which the data object is extracted from the json file.
```javascript
$.getJSON("url_to_json_file", function(data) {
            $scope.data = data;
        });
```


The expected ```data```  object have the following structure:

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
where the ```parameters``` array contains a list of parameters basically structured as described in the project Wiki home page.

Moreover, the ```parametersCategories``` property is an array defining categories for the form parameters.
This allows the interface to cluster the parameters into different categories, whose name is defined in the ```name``` property of each category definition.

The ```value``` property, that must be unique inside the ```parametersCategories``` array, is used to link each parameter to the belonging category.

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
        disabled: {type: "boolean"}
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

### Get computed results

Finally, inside the object passed to the ```json-gui``` tag, a new property is defined: 
```getComputedResults```. This property will contain a function that can be called to retrieve the final values of all parameters inside the form, calculated with their own ```computedResult``` property. 
This function will return an array structured as follows: 

```javascript
[
  {
    name: {type:"string"},
    parameterType: {type: "enum('float', 'integer', 'text', 'datetime', 'domains', 'select', 'fileupload')"},
    value: {type:"depends on parameterType"}
  }
]
```
where ```name``` contains the ```dbName``` of the parameter, and the type of the ```value``` property mirrors the parameterType value.


A complete example, that is also included in the project, is given [here]().
In particular, the ```index.html``` file represents the template, while in the controller, inside the ```js/mainController.js``` file, the ```json/wrf-arw.json``` file is parsed.

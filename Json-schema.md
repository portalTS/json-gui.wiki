Json-gui object Json-schema

Options [json-gui directive parameter]
```json
{
    "id":"/Options",
    "type":"object",
    "properties": {
        "viewOffset": {"type": "number"}
    },
    "required": [
    ]
}

```




Values [json-gui directive parameter]
```json
{
    "id":"/Values",
    "type":"array",
    "items": {
        "$ref": {"type": "ParameterValue"}
    }
 }
```

Data [json-gui directive parameter]
```json
{
    "id":"/Data",
    "type":"object",
    "properties": {
        "name": {"type": "string"},
        "dbName": {"type": "string"},
        "parametersCategories":  {"type": "array", "items": { "$ref": "/ParameterCategory"}},
        "parameters":  {"type": "array", "items": { "$ref": "/Parameter"}},
        "type": {"type": "string"}
    },
    "required": [
        "name",
        "dbName",
        "parametersCategories",
        "parameters",
        "type"
    ]
}
```
ParameterCategory
```json
{
    "id":"/ParameterCategory",
    "type":"object",
    "properties": {
        "name": {"type": "string"},
        "value": {"type": "integer"}
    },
    "required": [
       "name",
       "value"
    ]
}
```
Parameter
```json
{
    "id":"/Parameter",
    "type":"object",
    "properties": {
        "displayName": {"type": "string"},
        "dbName": {"type": "string"},
         "isValid": {"type": "string"},
        "parameterCategory": {"type": "integer"},
        "parameterType": {"type": "string"},
        "value": {
        	"type": "object",
       		"anyOf": [
                        {"$ref": "/DomainsValue"},
                        {"$ref": "/FileUploadValue"},
                        {"type": "integer"},
                        {"type": "number"},
                        {"type": "string"},
                        {"type": "null"}
]
        },
         "dependencies":  {"type": "array", "items": { "type": "string"}},
         "computedResult": {"type": "string"},
         "required": {
                  "oneOf": [
                          {"type": "boolean"},
                          {"$ref": "/DomainsRequired"}
                  ]
         },
         "disabled": {"type": "boolean"},
         "description": {"type": "string"},
         "values": {"type": "array", "items": { "$ref": "/SelectValues"}},
         "hasDate": {"type": "boolean"},
         "hasTime": {"type": "boolean"},
         "center": {"type": "object", "$ref": "/Point"},
         "mapZoom": {"type": "integer"},
         "onlyNested": {"type": "boolean"},
         "allowMarkersOutDomains": {"type": "boolean"},
         "maxDomains": {"type": "integer"},
         "maxMarkers": {"type": "integer"},
         "drawDomains": {"type": "boolean"},
         "drawMarkers": {"type": "boolean"},
         "maxSize": {"type": "string"},
         "minUpload": {"type": "integer"},
         "maxUpload": {"type": "integer"},
         "allowedExtensions": {
                "type": {
                        "oneOf":[
                                {"type": "string"},
                                {"type": "array", "items": {"type": "string"}}
                        ]
                }
         },
         "maxUpload": {"type": "integer"}
    },
    "required": [
        "displayName",
        "dbName",
        "value",
        "isValid",
        "parameterCategory",
        "parameterType",
        "dependencies",
        "computedResult",
        "disabled",
        "description"
    ]
}
```

Position
```json
{
    "id":"/Position",
    "type":"object",
    "properties": {
        "x": {"type": "number"},
        "y": {"type": "number"}
    },
    "required": [
        "x",
        "y"
    ]
}
```

ParameterValue
```json
{
    "id":"/ParameterValue",
    "type":"object",
    "properties": {
        "dbName": {"type": "number"},
        "parameterType": {"type": "number"},
        "value": {
        	"type": "object",
       		"anyOf": [
                        {"$ref": "/DomainsValue"},
                        {"$ref": "/FileUploadValue"},
                        {"type": "integer"},
                        {"type": "number"},
                        {"type": "string"},
                        {"type": "null"}
                ]
        }
    },
    "required": [
        "dbName",
        "parameterType",
         "value"
   ]
}
```




DomainsValue
```json
{
    "id":"/DomainsValue",
    "type":"object",
    "properties": {
        "domains": {
                "type": "array",
                "items": {
                	"$ref": "/DomainsRectanglesValue"
                }
         },
       "markers": {
                "type": "array",
                "items": {
                	"$ref": "/DomainsMarkersValue"
                }
         }
     },
    "required": [
        "domains",
        "markers"
 
   ]
}
```

DomainsRectanglesValue
```json
{
    "id":"/DomainsRectanglesValue",
    "type":"object",
    "properties": {
        "id": { "type": "integer" },
        "northEast": {
                "type": "object",
        	"$ref": "/Point"
         },
         "southWest": {
                "type": "object",
        	"$ref": "/Point"
         }
     },
    "required": [
        "id",
        "northEast",
        "southWest"
   ]
}
```
DomainsMarkersValue

```json
{
    "id":"/DomainsMarkersValue",
    "type":"object",
    "properties": {
        "id": { "type": "integer" },
        "lat": { "type": "number" },
        "long": { "type": "number" }
     },
    "required": [
        "id",
        "lat",
  	"long"
   ]
}
```
Point

```json
{
    "id":"/Point",
    "type":"object",
    "properties": {
        "lat": { "type": "number" },
        "long": { "type": "number" }
    },
    "required": [
        "lat",
  	"long"
   ]
}
```
FileUploadValue
```json
{
    "id":"/FileUploadValue",
    "type":"array",
    "items": {
    	"type": "object",
    	"properties": {
       		"fileName": {"type": "string"},
        	"data": {"type": "string"}
    	},
    	 "required": [
        "fileName",
        "data"
        ]
     }
 }
```


FloatValue

```json
{
    "id":"/FloatValue",
    "type":"number"
}
```
TextOrDateTimeValue
```json
{
    "id":"/TextOrDateTimeValue",
    "type":"string"
 }
```

SelectValues
```json
{
  "id":"/SelectValues",
  "type":"object",
  "properties": {
    "name": {"type": "string"},
    "value": {"type": "integer"}
  },
  "required": [
    "name",
    "value"
  ]
};
```
DomainsRequired
{
  "id":"/DomainsRequired",
  "type":"object",
  "properties": {
    "markers": {"type": "boolean"},
    "domains": {"type": "boolean"}
  },
  "required": [
    "markers",
    "domains"
  ]
};

Json-gui single component Json Schema

ComponentParameter [single component directives parameter]
```json
{
    "id":"/ComponentParameter",
    "type":"object",
    "properties": {
        "displayName": {"type": "string"},
        "dbName": {"type": "string"},
        "isValid": {"type": "string"},
        "value": {
        	"type": "object",
       		"oneOf": [
	        	{"$ref": "/DomainsValue"},
		        {"$ref": "/FileUploadValue"},
        		{"type": "integer"},
	        	{"type": "number"},
                        {"type": "string"},
                        {"type": "null"}
                ]
        },
         "required": {
                  "oneOf": [
                          {"type": "boolean"},
                          {"$ref": "/DomainsRequired"}
                  ]
         },
        "disabled": {"type": "boolean"},
        "description": {"type": "string"},
        "values": {"type": "array", "items": { "$ref": "/SelectValues"}},
         "hasDate": {"type": "boolean"},
         "hasTime": {"type": "boolean"},
        "center": {"type": "object", "$ref": "/Point"},
        "mapZoom": {"type": "integer"},
        "onlyNested": {"type": "boolean"},
        "allowMarkersOutDomains": {"type": "boolean"},
        "maxDomains": {"type": "integer"},
        "maxMarkers": {"type": "integer"},
        "drawDomains": {"type": "boolean"},
        "drawMarkers": {"type": "boolean"},
        "maxSize": {"type": "string"},
        "minUpload": {"type": "integer"},
        "maxUpload": {"type": "integer"},
        "allowedExtensions": {
                "type": {
                        "oneOf":[
                                {"type": "string"},
                                {"type": "array", "items": {"type": "string"}}
                        ]
                }
        },
        "maxUpload": {"type": "integer"}
    },
    "required": [
        "displayName",
        "dbName",
        "value",
        "isValid",
        "required",
        "disabled",
        "description"
    ]
}
```

Users can customize the Web Form rendered by Json-GUI mainly in two ways: 

1. the definition of further parameters ingested by the form - beyond the already available ones;
2. the definition of custom css of the web form page.

The possibility to extend the set of Json-GUI parameters enables the user to render and collect information about data types addressing his/her requirements: from specific parameters of a community; for scientific community examples can be provided by scientific notation, astronomical coordinates, etc, in more general context parameters often dealing with Web Forms, as URL and email addresses, can be useful. Users have to define also the logic connected to the new parameters, for example to implement validation rules of URL and email addresses users can exploit available javascript functions - that Json-GUI smoothly ingests.

A user can add his/her own customized fields by adding the directory **fieldtype** in **json-gui/js/directives/** containing the definition of the field and related logic, i.e. 
* **fieldtype.css** defining the css, 
* **fieldtype.html** defining the form, 
* **fieldtype.js** defining the schema and the logic of the object – i.e. validation rules.

  In this way a component **fieldtype** is defined.   To have a reference guide, user can refer to the files present in json-gui/js/directive/ float if interested in simple data type, and files present in json-gui/js/directives/fileupload for more complex data types. 

It is then necessary to modify the file  ** json-gui.ht m l*l  in **json-gui/js/directives/json-gui** by adding an object json-input corresponding to the fieldtype just built as specified the path of the directory, i.e. **json-gui/js/directives/ fieldtype**  

To customize the css of the render, a user can access the directory **json-gui/css/directives/** and modify the **parameters.css** file 
## Introduction 

Json-Gui is an **AngularJS** front-end module that dynamically generates a full-featured form-based web interface, including validation and constraints. 
Starting from a formal JSON configuration object describing a list of inputs (that can be a select, a text or integer input or other types), this module is able to build a form frame interface, with standard type - but also personalized - validation, also giving the possibility to define any constraint between inputs. 
Json-Gui is implemented as a front-end library, developed as a set of reusable AngularJS directive, each of which implements an input type adding internal validation.

This module simplifies and automatizes the design and the implementation of a standard web interface, reducing the development time.
In particular, in a scenario where the customer requests for a modification or an update on the user interface, the ability to modify the interface simply changing a configuration object allows a faster development cycle, especially when the customer can not provide a complete and punctual specification document.

This configuration object will contain a list of parameters, each one with various properties that will define their behavior.
In the following, the input, the process and the output of this module are described in details. 

As described in the README file, the developer has two options: 

- developing a complete form-based interface.
- developing standalone input components.

A basic usage for using standalone input components is given [here](https://github.com/portalTS/json-gui/wiki/Components);
while a basic usage for building a complete form-based interface is given [here](https://github.com/portalTS/json-gui/wiki/Complete-form-based-interface), while the possibility to custom fields and css is detailed [here](https://github.com/portalTS/json-gui/wiki/Custom-fields-and-css).

To build a JSON object, [Json-GUI-Builder](https://github.com/portalTS/Json-gui-builder) can be used. 
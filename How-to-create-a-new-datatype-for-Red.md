Welcome to a short introduction and tutorial on how to implement a new
datatype for Red in Red/System. This tutorial is an ongoing work created as
part of implementing a _money!_ type for Red.

# What are types in Red? #
Red offers a plethora of data types for special purpose needs. These types
range from basic types like _integer!_ and _float!_ to _color!_ to _time!_.
Each of these types define actions, which can be applied to them (add, subtract, sign) as well as can be used in combination with other types (adding a _float!_ value to a _time!_ value).

# How are these types structured? #
The bases of all types is the _red-value!_ type. This type is the most basic
data type in Red. Every other type in Red is a _red-value!_.

## Internal representation of data-types ##
Red is using an internal stack, which data/value is pushed to and popped from.
This stack has the following properties:

- 128bit aligned
- consisting of so called _cells_

## Cell ##
A cell is a structure datatype consisting of four 32bit fields, which represent the following properties:

- header: 32bit _integer!_
- data1: 32bit _integer!_
- data2: 32bit _integer!_
- data2: 32bit _integer!_

## Mapping of a data-type ##
Each data-type is using the cell structure as a generic basis, but the specialized structure of a data-type will use type casting to map the appropriate fields. The first two fields are mandatory and have a specific purpose, which is shown throughout this document.

# Creating a new data-type #
In the following chapter, each step necessary to create a new data-type is discussed. For this purpose we will create the data-type named _skill!_.

## Specifying the data-type ##
For the sake of simplicity, _skill!_ is a 32bit _integer!_ value.

To specify the type, we will open the following source file:
**_red/runtime/datatypes/structures.reds_**

On _line 17_ we can see the following statement:

> #define red-value!	cell!%

This defines _red-value!_ to be a definition of a _cell_, which means, that _red-value!_ is consisting of the same fields like a _cell_ describe above.

We can now use these fields to specify our data-type:
(One important note: each data-type needs to be padded to 128bit.)

```
red-skill!: alias struct! [
    header  [integer!]    ;-- cell header
    padding [integer!]    ;-- align value on 64-bit boundary
    value   [integer!]    ;-- 32-bit signed integer value
    _pad    [integer!]    ;-- 32-bit padding to the 128-bit cell boundary
]
```

Every data-type needs to be declared as a struct with specifying each field
of the underlying _cell_/_red-value!_ type.
The header is mandatory and needs to be a _32bit integer!_, as this will
specifies the **_unique identity number_** of the data-type.
All other fields can be used to represent the value of the new _data-type_.
As _skill!_ needs only one _32bit integer!_ value, we could use any of the three fields. For the sake of _64bit alignment_, we choose to store the data-type's value in the 3rd field and pad the structure to 128bits with a _32bit integer!_ value in the 4th field.
The second field is also an unused _32bit integer!_ to pad the value to a 64bit boundary.

Note: if a new data-type needs more than **96bits** of storage (**128bit minus 32bit** for the header), one field needs to **store a pointer to an allocated buffer**, which is outside the scope of this introduction for now.

The file can now be saved with the _skill_ specification in it.

## Adding the new datatype to the available data-types in Red ##
For a data-type to be usable, we need to make Red aware of it. For this purpose we open the following source file: **__red/runtime/macros.reds__**

This file defines the **__unique identity number__** mentioned before. Remember, that this Id needs to be **unique**, therefore we add it at the end of the **_datatypes! enum_**.
Note: this is a manual task for now and will be changed to an automatic one in the future.
Let's add it to the enum:

```
TYPE_MONEY    ;-- 31    49 ;-- needs to be last
```

31 is the Id in hexadecimal and 49 in decimal values. Make sure this Id value is the last and highest in the enum!

Before saving and closing the file, take a look at the **_actions! enum_**. It defines all actions a data-type can implement with **_make_**, **_to_**, **_form_** and **_mold_** being mandatory (they can point to the same function pointer, if the behavior of the data-type allows it). Those mandatory actions are needed for creating and viewing the values and results of the actions on the screen.

## Implementing the mandatory actions of our new data-type ##
Each data-type needs to implement basic properties called actions. Their
purpose is to interact with the data-type and apply
specific functionality on it, like creating, displaying, adding, subtraction, sign checking or other actions. These actions are the specific implementation and are just function pointers, which will be called by interpreter or compiler, whenever analyzed by the lexer.

Let's create a new file called **_skill_** below the datatypes path (**_/red/runtime/datatypes/skill.reds_**) and look at the mandatory actions.

## Preparing the new data-type for the lexer and compiler ##
Welcome to a short introduction and tutorial on how to implement a new
datatype for Red in Red/System. This tutorial is an ongoing work created as
part of implementing a _money!_-type for Red.

**NOTE**: the reference to **_date!_** is only to see more clearly, where the files have
to be edited.

# What are types in Red? #
Red offers a plethora of data types for special purpose needs. These types
range from basic types like _integer!_ and _float!_ to more specific ones, like _time!_ or _image!_.
Each of these types defines actions, which we can apply to them (add, subtract, sign) as well as can be used in combination with other types (adding a _float!_ value to a _time!_ value).

# How are these types structured? #
The bases of all types is the _red-value!_ type. This type is the most basic
data type in Red. Every other type in Red is a _red-value!_.

## Internal representation of data-types ##
Red is using an internal stack, which data/value is pushed to and popped from it.
This stack has the following properties:

- 128bit aligned
- consisting of so-called _cells_

## Cell ##
A cell is a structured datatype consisting of four 32-bit fields, which represent the following value:
```
header: 32bit integer!
data1:  32bit integer!
data2:  32bit integer!
data3:  32bit integer!
```

## Mapping of a data-type ##
Each data-type is using the cell structure as a general basis, but the specialized structure of a data-type is type-casting to map the appropriate fields. The first two fields are mandatory and have a specific purpose, which I show throughout this document.

# Creating a new data-type #
In the following chapter, I am discussing each step necessary to create a new data-type. For this purpose, we create the data-type named _skill!_.

## Specifying the data-type ##
For the sake of simplicity, _skill!_ is a 32bit _integer!_ value.

To specify the type, we will open the following source file:
**_red/runtime/datatypes/structures.reds_**

On _line 17_ we can see the following statement:

> #define red-value!    cell!

The above line defines _red-value!_ to be a definition of a _cell_, which means, that _red-value!_ is consisting of the same fields as a _cell_ describe above.

We can now use these fields to specify our data-type:
(One important note: we need to pad each data-type so it aligns with 128 bit boundary.)

```
red-skill!: alias struct! [
    header  [integer!]                                ;-- cell header
    padding [integer!]                                ;-- align value on 64-bit boundary
    value   [integer!]                                ;-- 32-bit signed integer value
    _pad    [integer!]
]
```

As shown above, we need to declare every data-type needs as a struct with specifying each field
of the underlying _cell_/_red-value!_-type.
The header is mandatory and needs to be a _32bit integer!_, as this will
specifies the **_unique identity number_** of the data-type.
All other fields can be used to represent the value of the new _data-type_.
As _skill!_ needs only one _32bit integer!_-value, we could use any of the three fields. For the sake of _64bit alignment_, we choose to store the datatype's value in the 3rd field and pad the structure to 128bits with a _32bit integer!_-value in the 4th field.
The second field is also an unused _32bit integer!_ to pad the value to a 64bit boundary.

Note: if a new data-type needs more than **96bits** of storage (**128bit minus 32bit** for the header), one field needs to **store a pointer to an allocated buffer**, which is outside the scope of this introduction for now.

We can now save the file with the _skill_ specification in it.

## Adding the new datatype to the available data-types in Red ##
For a data-type to be usable, we need to make Red aware of it. For this purpose we open the following source file: **__red/runtime/macros.reds__**

This file defines the **__unique identity number__** mentioned before. Remember, that this Id needs to be **unique**; therefore we add it at the end of the **_datatypes! enum_**.
Note: this is a manual task for now, and the core team is changing it to an automatic one in the future.
Let's add it to the enum:

```
TYPE_SKILL ;-- 30    48
```

IMPORTANT: TYPE_IMAGE needs to come last, so we also have to fix its entry.
```
TYPE_IMAGE ;-- 31    49 ;-- needs to be last
```

30 is the Id in hexadecimal and 48 in decimal values. Make sure this **Id** value is the **last and highest in the enum before TYPE_IMAGE**!

Before saving and closing the file, take a look at the **_actions! enum_**. It defines all actions a data-type can implement with **_make_**, _**to**_, **_form_** and **_mold_** being mandatory (they can point to the same function pointer if the behavior of the data-type allows it). We need those necessary actions for creating and viewing the values and results of the actions on the screen.

There are three final steps we need to do.
At first, we need to add the definition of our data-type to the
data-type.
Add the following into the file **_/red/environment/datatypes.red_**:
```
[...]
date!:  make datatype! #get-definition TYPE_DATE
skill!: make datatype! #get-definition TYPE_SKILL
```

Second, we need to add our new symbol to the build-environment:
Open the file **_/red/environment/scalars.red_** and add our new data-type to
the scalar word:
```
scalar!: union number! make typeset! [char! pair! tuple! time! date! skill!]
```

Third, we need to define the symbol.
Open the file **_/red/runtime/datatypes\common.reds_** and add the skill word
to the **_words_**:
```
float!:            -1
skill!:            -1
```

moreover, the **_build_**:
```
float!:            symbol/make "float!"
skill!:            symbol/make "skill!"
```

## Implementing the mandatory actions of our new data-type ##
Each data-type needs to implement basic properties called actions. Their
purpose is to interact with the data-type and apply specific functionality to it, e.g., creating, displaying, adding, subtraction, sign checking or other actions. These actions are the specific implementation and are just function pointers, which is called by interpreter or compiler, whenever analyzed by the lexer.

Let's create a new file called **_skill_** below the datatypes path (**_/red/runtime/datatypes/skill.reds_**) and look at the mandatory actions.
The mandatory actions as mentioned above are **_make_**, _**to**_, **_form_** and **_mold_**

**_make_** has the following function header:
```
make: func [
    proto    [red-skill!] ; protocol of the callee type (skill)
    spec     [red-value!] ; specification of the caller type
    type     [integer!]   ; the type ID we specified for our new type (30)
    return:  [red-skill!] ; return type, which is our skill type
]
```

The function body implements code to create a new skill type.

Now we implemented the code of **_make_**, _**to**_, **_form_** and
**_mold_** we set the function pointers to the functions in the init-block (
we can use the function pointer of **_make_** also for **_to_**, as they don't have a different logic).

After we set the function pointers, we need to let the compiler know, that
the function pointers support a new type. Therefore we open the file **__/red/environment/actions.red__** and add the red-skills to the functions
we implemented. We only need to modify the operator functions, as the functions make, to, form and mold take **_any-type!_**. Keep in mind that we called our type **_skill_**, only our structure is called **_red-skill_**.

Once completed, we need to add the new type to the run-time wrapper.
Open the file **_/red/runtime/red.reds_** and include the new type.
For keeping it structured, we add it after the last type:
```
[...]
#include %datatypes/date.reds
#include %datatypes/skill.reds
```

At the same time, we need to call the init function of our new type:
```
[...]
date/init
skill/init
```

Additionally, we set the verbosity argument:
```
[...]
date/verbose:  verbosity
skill/verbose: verbosity
```

## Preparing the new data-type for compiling with the REBOL SDK ##
Open the file **_/red/build/includes.r_** and add **_skill.reds_** to
**_%runtime/_**:
```
%date.reds
%skill.reds
```

## Compiling the runtime ##
After we finished everything, its time to compile console with the new
run-time. All we need to do is entering the following command into the REPL:
```
do/args %red.r "-r %environment/console/CLI/console.red"
```

Have fun!

The implementation of the skill!-type can be found in this link: [skill.reds](https://gist.github.com/BeardPower/6523871b6a60c8a3a4682b202c83ae5d)
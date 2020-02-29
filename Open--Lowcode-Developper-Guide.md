Table of Content

* [Architecture](#Architecture)
* [Development Environment](#Development-Environment)
* [Declaration of Data Objects](#Declaration-of-Data-Objects)
* [Development on Open Lowcode](#Development-on-Open-Lowcode)

# Architecture

Open Lowcode framework allows to build quickly an application. 
An application is made of different modules. A module is composed of coupled data objects. 
A data object is made of “bricks”: fields and properties.

![Application Architecture](https://openlowcode.com/wp-content/uploads/2020/02/ApplicationArchitecture-1.svg)

When a data object is defined, the Gallium framework will build automatically all the action and pages necessary for the application to work. Just define your data objects, and you get a working application.
Gallium uses a three-tier architecture with:
 * the database storing all database
 * An application server managing business logic and security
 * A client that displays pages from server and launches actions to the server

![Execution Architecture](https://openlowcode.com/wp-content/uploads/2020/02/ExecutionArchitecture.svg)

# Development Environment

To develop an Open Lowcode Application, you need a java project with the following content

|Library|Jar Name|IDE|Client|Server|
|-------|--------|---|------|------|
|Derby database|Derby.jar|||Yes (for local tests)|
|Server JAR|OLcServer.jar|Yes||Yes|
|Client JAR|OLcClient.jar|Yes|Yes|Yes (for download during client upgrade procedure)|
|Javamail library|Javax.mail.jar|Yes||Yes|
|Apache PDF Library|commons-logging.jar<br>fontbox-2.0.7.jar<br>pdfbox-2.0.7.jar|Yes|Yes|Yes|
|Apache POI (to generate and read spreadsheets)|commons-collections4-4.2.jar<br>commons-compress-1.18.jar<br>poi-4.0.1.jar<br>poi-ooxml-4.0.1.jar<br>poi-ooxml-schemas-4.0.1.jar<br>xmlbeans-3.0.2.jar|Yes||Yes|
|Javafx runtime|Jfxrt.jar|Yes|Yes||

In your IDE, for every application module, the following folders will be used. In the example below, the module path is defined as `bugkiller.app`. An application is made of:
 * A model file that is written by the user. If you only assembly bricks on objects, you just have to write this file1
 * Automatically Generated classes: they are built by running the generation script on the model, and contain all files necessary for the application to work.
 * You may need to develop your own custom actions, custom pages and utilities if you declare some in the model file

Automatic generation is launched for a package by running the java class Module ( `org.openlowcode.design.module.Module` ) with as a unique argument the class of your module model (e.g.  `bugkiller.model.BugKiller` ).

To run the Open Lowcode server, you need to deploy the compiled classes of your module on the server. There is no need to deploy the classes on the client.
The diagram below showns an example of the structure of an Open  Lowcode project in an IDE

![IDE Structure Example](https://openlowcode.com/wp-content/uploads/2020/02/IDEStructure.svg)

**There is a risk your module model is overwritten at code generation if it is present in the core folder of your module, and has the same class name as the module (e.g. your root folder is bugkiller.app, and your module name is Bugkiller: you should not put your model in the path bugkiller.app.Bugkiller).**

# Declaration of Data Objects

## Data objects

A data object is declared by a command as per the example below. The name of data object has to be unique across the different packages. It is possible to specify that the data object will appear in the menu of the module by specifying “false” to the  “force hide” parameter in the last argument of the definition.

```java
appuser = new DataObjectDefinition("appuser","Application User",this,false);
```
When set as visible (forcehide false), the search page  for the object (called 'Start With...') appears in the module menu.

![Module Menu](https://openlowcode.com/wp-content/uploads/2020/02/ModuleMenu.png)

## Fields

A field can be added to a data object by a command as per the example below

```java
appuser.addField(new StringField("EMAIL",
   "E-Mail",
   "e-mail at which the user can be reached. The system may send e-mails at this address",
   80,
   StringField.INDEXTYPE_EASYSEARCH));
```

|Name|Feature|Artefact Declaration|
|----|-------|--------------------|
|StringField|A text field of specified length, can be made searchable||
|DecimalField|A field to store a decimal number||
|TimestampField|A precise date and time||
|EncryptedStringField|Text field that will be transported and stored encrypted|Note: can be encrypted two ways (encrypted text can be retrieved) or one-way (only possible to compare a text with the encrypted reference to check if they are equal)|
|ChoiceField|A choice field holding one value in  a predefined list|Choice Fields uses a ChoiceCategory that needs to be declared and registered in the package.|
|MultipleChoiceField|A choice field holding several values in a predefined list|Choice Fields uses a ChoiceCategory that needs to be declared and registered in the package.|
|TimePeriodField|A field holding a time period (year, quarter, month...)||


**Note: a LargeBinary field is also present but should not be used directly on a data object. You should use instead the FileContent or ImageContent properties.**

## Properties

A property provides an object with value added features.  It can be added to a data object by a command as shown below

```java
appuser.addProperty(new StoredObject());
```
Properties can have business rules added to precise the behaviour of the property.

### Object Simple Properties

The following properties are available

|Name|Feature|Dependent Properties|Business Rules|
|----|-------|--------------------|--------------|
|StoredObject|Allows persistence in database (do not use for transient objects such as reports)|||
|UniqueIdentified|Identifies an object, allows to update it|StoredObject||
|CreationLog|Stores the date of creation and user who created the object|UniqueIdentified|CreationLog Change Display|
|UpdateLog|Stores the date of update and user who updated the object|UniqueIdentified|Updatelog Change Display|
|Numbered|A unique number for the object|UniqueIdentified|The number can be autogenerated by specifying an autonumbering rule|
|Named|A “title” for the object|UniqueIdentified|The name can be autogenerated by specifying an autonaming rule|
|Iterated|Records all updates of the object|UniqueIdentified||
|ImageContent|Displays an image on the object|UniqueIdentified||
|FileContent|Allows to store file as an attachment|UniqueIdentified||
|ComputedDecimal|A calculated field that can use decimal fields or other computed fields on the object or linked objects||
|Timeslot|Manages the object as a period of time with start date and end date||
|Schedule|Manage a schedule as a list of objects with timeslot, with an auto-link to manage dependencies|Timeslot||

**Note: the property genericlink should not be used directly.**

### Lifecycle and Workflows

The following properties are available in this area

|Name|Feature|Dependent Properties|Business Rules|
|----|-------|--------------------|--------------|

|Lifecycle|Provides a status to the object|UniqueIdentified|Roll-up lifecycle state to parent|
|TargetDate|Allows to record a target date for closing the object|Lifecycle||
|SimpleTaskWorkflow|A  one task workflow that will allow to dispatch objects to team|Lifecycle||
|ComplexWorkflow|A multi-task workflow|Lifecycle||
|PrintOut|A generated pdf document|Lifecycle<br>FileContent||



## Fields and Properties priorities



## Specific object Layout

## Privileges

# Development on Open Lowcode

## Utilities

## Actions

## Pages

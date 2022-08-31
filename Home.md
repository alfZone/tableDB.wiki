# Welcome to the TableBD wiki!

The idea for this class is to provide a simple way to manage a database table. With some configurations we can list a tables, add a new record, change and update a record, delete a record and insert several records using a csv file.


It is intended to manage a database table providing some properties.

To use it, two more classes and a template file in HTML (TableBD.html) are needed. Class and template are provided in the package and a HTML file that is an example (exempleUserManager.php) of use is also provided..

# Images

[[https://github.com/alfZone/tabledb/blob/main/images/main.JPG|alt=main]]

[[https://github.com/alfZone/tabledb/blob/main/images/new.JPG|alt=new]]

[[https://github.com/alfZone/tabledb/blob/main/images/import.JPG|alt=import]]

[[https://github.com/alfZone/tabledb/blob/main/images/del.JPG|alt=delete]]

[[https://github.com/alfZone/tabledb/blob/main/images/edit.JPG|alt=edit]]

# Install

Download files to a server folder.
The Database and simple_html_dom classes must be included in the TableBD class

you need to decompress simple_html_dom.zip.

## If you don't use a class loaders

If you don't uses a class autoload you need to change the lines in the class TableBD.php

`use classes\db\Database;`
`use classes\simplehtmldom\simple_html_dom;`

to 

`include_once("Database.php");
include_once("simplehtmldom\simple_html_dom");`

also you need to hide all `use ` and `namespace ` evocation in TableBD.php

`//namespace classes\db;`
`//use classes\db\Database;`
`//use classes\simplehtmldom\simple_html_dom;`
`//use DOMDocument;`
`//use DomXPath;`

and in the top of simple_html_dom.php

`//namespace classes\simplehtmldom;`



# Basic usage

A php file must be created, as in the example exempleUserManager.php taht is also included in the package

     
                                                                       //set the fields you want fill when creating a new record     
     $table= new TableBD();                                            //create an object
     $table->setTemplate("templatePath/tables.html");                  //define the template path
     $table->setTitle("Users List");                                   //set a page title
     $table->prepareTable("users");                                    //prepare a database table. In the exemple the table name is users 
     $table->setFieldsAtive("id, nome, login, email, ativo", 'ver');   //set the fields you want to see in the list    
     $table->setFieldPass("passw",0, "md5");                           //define field name passw as a password, hidding the file 
                                                                       //when typing and encriped when saveded in database
     $table->setFieldsAtive("nome, login, pass, email, tipo, ativo", 'novo');    //set the fields you want fill when creating a new record
     $table->setFieldsAtive("nome, login, pass, email, tipo, ativo", 'csv');     //set the fields you want fill when importing a set of records
     $table->setFieldsAtive("nome, login, pass, email, tipo, ativo", 'editar');  //set the fields you want fill when editing a record
     $table->setFieldList("tipo",1,"SELECT `id`, `userType` FROM `userTypes`  order by `userType` ");
     $table->setFieldList("ativo",2,"0=>inativo,1=>ativo");
     $table->setLinkPage("viewRecordPage.php");
     //$table->setLabel('title',"Título");
     //$table->preparaSQLparaAccao('novo');
     //$table->fazlista();
     //$table->includes(); 
     //$table->formulario();
     $table->showHTML();


To create the class we use `$table= new TableBD();`

We can customize a [[Template Page|TemplatePage]]. To define this page template to be used with the table we indicate the path in `$table->setTemplate("templatePath/tables.html");`

The table title is changed using the `$table->setTitle("Users List");` method;

The choice of the table to be generated is done in the property `$table->prepareTable("users");`

We can decide which fields of the table we are going to see according to the operation we are performing. In the property $`table->setFieldsActive("id, name, login, email, asset", 'list');` we indicate in a string the table fields separated by commas in the first parameter and the action in the second. Possible actions are:
* list or see - the list of columns in the table;
* new - the list of fields to be shown when we are adding a new record;
* edt - the list of fields to be shown when editing a record;
* csv - the list of fields to be added in an import


we use `$table->setFieldPass("password",0, "md5");` to indicate if a field is of type password and which encryption key should be used


When the table we are using has foreign keys or has encoded values, it is possible to transform these fields to receive values ​​from a SQL querie from other tables or receive a list of values or both.
In the case of a query to another database table, we use the property `$table->setFieldList("type",1,"SELECT `id`, `userType` FROM `userTypes` order by `userType` ");` The first parameter is the name of the field. The second is the type of list, that can be:
* 1 - sql query; 
* 2 - list of fields;
* 3 - both sql + values.  

The third parameter is a SQL statement where we pass the ID and then the text field.
In the case of a list, we change the second and third parameters (`$table->setFieldList("active",2,"0=>inactive,1=>active");`)
putting 2 in the second (2 - list of fields) and the third is a string with the list of options, separated by comma, with the for key => value.

Both can combine SQL select with more values defined manually. For exemple `$table->setField List("codUser",3,"SELECT `id`, `name` FROM `users` order by `name`|0=>Not defined");`

### Link for other page

In the property `$table->getLinkPage("viewRecordPage.php");` we can indicate which page should be opened to show a record. A new icon will appear for this. An id (record key) will be pass on the url.

### Field label

We can use the database field comment to label a field ou the function `setLabel(field,label)`;




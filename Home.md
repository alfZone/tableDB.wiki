# Welcome to the TableBD wiki!

The goal of this class is to simplify database table management. With a few configurations, you can list tables, add new records, update records, delete records, and insert multiple records using a CSV file.

The purpose of this class is to offer easy database table management.

To use it, two additional classes and an HTML template (TableBD.html) are required. The classes and template are included in the package and an example HTML file (exempleUserManager.php) of usage is provided.

# Images

[[https://github.com/alfZone/tabledb/blob/main/images/main.JPG|alt=main]]

[[https://github.com/alfZone/tabledb/blob/main/images/new.JPG|alt=new]]

[[https://github.com/alfZone/tabledb/blob/main/images/import.JPG|alt=import]]

[[https://github.com/alfZone/tabledb/blob/main/images/del.JPG|alt=delete]]

[[https://github.com/alfZone/tabledb/blob/main/images/edit.JPG|alt=edit]]

# Concept

The next image shows the conceptual model for TableDB. The web client accesses the configuration file (exampleUserManager.php), which is where we configure the attributes to be shown in every CRUD operation. We will expand on this in more detail in the **Basic Usage** chapter.

The configuration file (exampleUserManager.php) calls the TableDB class, which uses TableDB.html as a template to prepare an HTML table for CRUD database operations. The HTML table also includes modal forms for performing CRUD tasks.

The Database.php class connects to the MySQL database. The configuration for the connection is set in another file named config.php.


![tableDB](https://github.com/alfZone/tableDB/assets/47450247/29d9d0a0-7132-49c6-b507-1c4ddc8ee275)


# Install

Download the files to a server directory. The "Database" and "simple_html_dom" classes must be incorporated into the "TableBD" class directory.

It is necessary to unzip the "simple_html_dom.zip" file.

## If you don't use a class loaders

If you don't uses a class autoload you need to change the lines in the "TableBD.php" class.

`use classes\db\Database;`
`use classes\simplehtmldom\simple_html_dom;`

to 

`include_once("Database.php");
include_once("simplehtmldom\simple_html_dom");`

Additionally, you need to comment out all references to use and namespace in the "TableBD.php" class.

`//namespace classes\db;`
`//use classes\db\Database;`
`//use classes\simplehtmldom\simple_html_dom;`
`//use DOMDocument;`
`//use DomXPath;`

And at the top of simple_html_dom.php

`//namespace classes\simplehtmldom;`



# Basic usage

A PHP file must be created, similar to the example file "exempleUserManager.php" that is included in the package.

     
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

We can customize a [[Template Page|TemplatePage]]. To define this page template to be used with the table, we indicate the path in `$table->setTemplate("templatePath/tables.html");`

The table title is changed using the `$table->setTitle("Users List");` method;

The choice of the table to be generated is done in the property `$table->prepareTable("users");`

We can choose which table fields to display based on the operation being performed. In the property $table->setFieldsActive("id, name, login, email, asset", 'list');, we specify the fields separated by commas in the first parameter and the action in the second. Possible actions are:* list or see - the list of columns in the table;
* new - the list of fields to be shown when we are adding a new record;
* edt - the list of fields to be shown when editing a record;
* csv - the list of fields to be added in an import


We use $table->setFieldPass("password", 0, "md5"); to specify that a field is of type password and what encryption method to use.


When the table in use has foreign keys or encoded values, it's possible to modify these fields to receive values from a SQL query to other tables or a list of values, or both.
For a query to another database table, we use the property $table->setFieldList("type", 1, "SELECT id, userTypeFROMuserTypesorder byuserType ");. The first parameter is the field name. The second is the type of list, which can be:
* 1 - sql query; 
* 2 - list of fields;
* 3 - both sql + values.  

The third parameter is a SQL statement that retrieves the ID and the text field.
For a list, we modify the second and third parameters ($table->setFieldList("active", 2, "0=>inactive,1=>active");)
by setting 2 in the second (2 - list of fields) and a string with the list of options separated by commas with the format key => value in the third.
Both can combine SQL select with more values defined manually. For exemple `$table->setField List("codUser",3,"SELECT `id`, `name` FROM `users` order by `name`|0=>Not defined");`

### Link for other page

In the property $table->getLinkPage("viewRecordPage.php");, we can specify the page to open for displaying a record. A new icon will appear for this. The record key (ID) will be passed in the URL.

### Field label

We can either use the database field comment as a label for a field, or use the function setLabel(field, label) to set a custom label.




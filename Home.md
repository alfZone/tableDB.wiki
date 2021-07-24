``Welcome to the TableBD wiki!

The idea for this object is to provide a simple way to manage a databes table. With some configurations we can list a tables, add a new record, change and update a record, delete a record and insert several records using a csv file.


It is intended to manage a database table providing some properties.

To use it, two more classes and an HTML file are needed. Classes are provided in the package and an example HTML file is also provided.

# Install

Download files to a server folder.
The Database and simple_html_dom classes must be included in the TableBD class

# Basic usage

a php file must be created, as in the example exempleUserManager.php also included in the package

     $table= new TableBD();
     $table->setTemplate("templatePath/tables.html");
     $table->setTitle("Users List");
     $table->prepareTable("users");
     $table->setFieldsAtive("id, nome, login, email, ativo", 'ver');
     $table->setFieldPass("senha",0, "md5");
     $table->setFieldsAtive("nome, login, pass, email, tipo, ativo", 'novo');
     $table->setFieldsAtive("nome, login, pass, email, tipo, ativo", 'csv');
     $table->setFieldsAtive("nome, login, pass, email, tipo, ativo", 'editar');
     $table->setCampoLista("tipo",1,"SELECT `id`, `userType` FROM `userTypes`  order by `userType` ");
     $table->setCampoLista("ativo",2,"0=>inativo,1=>ativo");
     $table->setPaginaVer("viewRecordPage.php");
     //$tabela->setLabel('title',"Título");
     //$tabela->preparaSQLparaAccao('novo');
     //$tabela->fazlista();
     //$tabela->includes(); 
     //$tabela->formulario();
     $table->showHTML();


To create the class we use `$table= new TableBD();`

We can customize a [[Template Page|TemplatePage]]. To define this page template with the table we indicate the path in `$table->setTemplate("templatePath/tables.html");`

The table title is changed using the `$table->setTitle("Users List");` method;

The choice of the table to be generated is done in the property `$table->prepareTable("users");`

We can decide which table fields we are going to see according to the operation we are performing. In the property $`table->setFieldsActive("id, name, login, email, asset", 'list');` we indicate in a string the table fields separated by commas in the first parameter and the action in the second. Possible actions are:
* list or see - the list of columns in the table;
* new - the list of fields to be shown when we are adding a new record;
* edt - the list of fields to be shown when editing a record;
* csv - the list of fields to be added in an import


we use `$table->setFieldPass("password",0, "md5");` to indicate if a field is of type password and which encryption key should be used
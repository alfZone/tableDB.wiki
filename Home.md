Welcome to the TableBD wiki!

The idea for this object is to provide a simple way to manage a databes table. With some configurations we can list a tables, add a new record, change and update a record, delete a record and insert several records using a csv file.


It is intended to manage a database table providing some properties.

To use it, two more classes and an HTML file are needed. Classes are provided in the package and an example HTML file is also provided.

# Install

Download files to a server folder.
The Database and simple_html_dom classes must be included in the TableBD class

# Usage

a php file must be created, as in the example exempleUserManager.php also included in the package

`$table= new TableBD();

$table->setTemplate("../templates/matrixAdmin/tables.html");`
1. $table->setTitulo("Lista de Utilizadores");`
1. `$table->preparaTabela("users");`
1. `$table->setAtivaCampos("id, nome, login, email, ativo", 'ver');`
1. `$table->setCampoPass("senha",0, "md5");`
1. `$table->setAtivaCampos("nome, login, pass, email, tipo, ativo", 'novo');`
1. `$table->setAtivaCampos("nome, login, pass, email, tipo, ativo", 'csv');`
1. `$table->setAtivaCampos("nome, login, pass, email, tipo, ativo", 'editar');`
1. `$table->setCampoLista("tipo",1,"SELECT `id`, `userType` FROM `userTypes`  order by `userType` ");`
1. `$table->setCampoLista("ativo",2,"0=>inativo,1=>ativo");`
1. `$table->setPaginaVer("viewRecordPage.php");`
1. `//$tabela->setLabel('title',"Título");`
1. `//$tabela->preparaSQLparaAccao('novo');`
1. `//$tabela->fazlista();`
1. `//$tabela->includes(); `
1. `//$tabela->formulario();`
1. `$table->showHTML();``


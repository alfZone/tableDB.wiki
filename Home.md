Welcome to the TableBD wiki!

The idea for this object is to provide a simple way to manage a databes table. With some configurations we can list a tables, add a new record, change and update a record, delete a record and insert several records using a csv file.


It is intended to manage a database table providing some properties.

To use it, two more classes and an HTML file are needed. Classes are provided in the package and an example HTML file is also provided.

# Install

Download files to a server folder.
The Database and simple_html_dom classes must be included in the TableBD class

# Usage

a php file must be created, as in the example exempleUserManager.php also included in the package

     `$table= new TableBD();$table= new TableBD();
$table->setTemplate("../templates/matrixAdmin/tables.html");
$table->setTitulo("Lista de Utilizadores");
$table->preparaTabela("users");
$table->setAtivaCampos("id, nome, login, email, ativo", 'ver');
$table->setCampoPass("senha",0, "md5");
$table->setAtivaCampos("nome, login, pass, email, tipo, ativo", 'novo');
$table->setAtivaCampos("nome, login, pass, email, tipo, ativo", 'csv');
$table->setAtivaCampos("nome, login, pass, email, tipo, ativo", 'editar');
$table->setCampoLista("tipo",1,"SELECT `id`, `userType` FROM `userTypes`  order by `userType` ");
$table->setCampoLista("ativo",2,"0=>inativo,1=>ativo");
$table->setPaginaVer("viewRecordPage.php");
//$tabela->setLabel('title',"Título");
//$tabela->preparaSQLparaAccao('novo');
//$tabela->fazlista();
//$tabela->includes(); 
//$tabela->formulario();
$table->showHTML();`
`$table->setTemplate("../templates/matrixAdmin/tables.html");`
`$table->setTitulo("Lista de Utilizadores");`
`$table->preparaTabela("users");`
`$table->setAtivaCampos("id, nome, login, email, ativo", 'ver');`
`$table->setCampoPass("senha",0, "md5");`
`$table->setAtivaCampos("nome, login, pass, email, tipo, ativo", 'novo');`
`$table->setAtivaCampos("nome, login, pass, email, tipo, ativo", 'csv');`
`$table->setAtivaCampos("nome, login, pass, email, tipo, ativo", 'editar');`
`$table->setCampoLista("tipo",1,"SELECT `id`, `userType` FROM `userTypes`  order by `userType` ");`
`$table->setCampoLista("ativo",2,"0=>inativo,1=>ativo");`
`$table->setPaginaVer("viewRecordPage.php");`
`//$tabela->setLabel('title',"Título");`
`//$tabela->preparaSQLparaAccao('novo');`
`//$tabela->fazlista();`
`//$tabela->includes(); `
`//$tabela->formulario();`
`$table->showHTML();`
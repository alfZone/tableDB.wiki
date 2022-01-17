# The TemplatePage

You can use any template page you want, acording with the site design. But some elements are mandatory.

## Mandatory elements

* .tbTitle -  page title
* .titleTable -  table header and footer replaced with table attributs of database. if you don't want to use footer on the table don't add it.

* #bodyTable - table body that will be filled with records
* #bnew - Only one button to add record to the database
* #bcsv - Only one button to import redords to database

The buttons to be repeat in each line
* .bdel - Only one button to delete record into the database
* .bedit - Only one button to edit record into the database
* .bsee - Only one button open an external page to see a select record
* #mytable - id for the table to be filtered using javascript or jquery

3 modals forms:
#frmIU - Form with one type of input for construct de new/update form modal. Must include:
> * - <input type="hidden" id="do" name="do" value="ci"> - tu flag the action to perform
> *               #frmIOTitulo -  for the title of modal
> *               .tbTitle -  the table title (optional)
> *               <input type="text"
> *               <input type="password"
> *               <select 
> *               <input type="date"
> *               <textarea id="textAreaN">
> *               <input type="checkbox" 
#frmD - Form for confirm record delete. Must include:
              <input type="hidden" name="do" value="cd">
              <input type="hidden" id="deleteKey" name="id" value="">
              #delId elemento to presente the key of the record
              #delText element to show text (record description)
              .tbTitle -  the table title (optional)
#frmCSV - Form for importe csv file. Must include:
              <input type="hidden" name="do" value="csv">
              #importLst - for update de list of fields
              .tbTitle -  the table title (optional)
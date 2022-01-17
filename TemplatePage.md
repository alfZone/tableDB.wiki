# The TemplatePage

By defaul we offer a TableBD.html template page, but you can use any template page you want, acording with the site design. But some elements are mandatory.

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

3 modals forms

## Add or Update form

this form with the HTML id #frmIU is a form with one type of each HTML input element, for building the record new/update modal form.

Must include:
> * `<input type="hidden" id="do" name="do" value="ci">` - to flag the action to perform
> * #frmIOTitulo -  for the title of modal form
> * tbTitle -  the table title (optional)
> * `<input type="text"` - for text fields
> * `<input type="password"` - for password fields
> * `<select` - for a list of values
> * `<input type="date"` - for a date field
> * `<textarea id="textAreaN">` - for field text rich in text formats.
> * `<input type="checkbox"` - for a checkbox

## Modal form to delete

An modal form to confirmation before delete a record should be added.

Must include:
> * an id #frmD
> * `<input type="hidden" name="do" value="cd">` - to flag the action to perform
> * `<input type="hidden" id="deleteKey" name="id" value="">` - to recibe the key field
> * #delId element to presente the key of the record
> * #delText element to show text (record description)
> *.tbTitle - the table title (optional)

## Modal form for importing records

We can use a csv file to bulk import records

#frmCSV - Form for importe csv file. Must include:
              <input type="hidden" name="do" value="csv">
              #importLst - for update de list of fields
              .tbTitle -  the table title (optional)
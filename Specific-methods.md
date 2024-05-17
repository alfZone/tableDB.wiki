# Specific methods
 
## Readonly, Update, and Full Control
### `setAutentication($mode)`

This method is used to define the default permissions for a user regarding their ability to view, create, delete, and modify records. The `$mode` parameter specifies the level of access granted to the user. The available modes and their respective permissions are as follows:
* a - All possibilities (default value) - The user can view, create new records, delete records, and make changes.
* u - Update - The user can only change data. 
* r - Read - The user can only view records. 
* e - Edit - The user can only edit records. 
* n -  New - The user can only create new records.
* v - External page to view - The user can view more pages. Use the `setLinkPage($page, $style=0)` method for more details.

####Usage Example
To use the `setAuthentication` method, you need to call it with the appropriate `$mode` parameter based on the level of access you want to grant. Here are some examples:

* Grant Full Access (Default) `setAuthentication('a');`
* Grant Update Only Access `setAuthentication('u');`
* Grant Read Only Access `setAuthentication('r');`
* Grant Edit Only Access `setAuthentication('e');`
* Grant New Record Creation Only Access `setAuthentication('n');`
* Grant External Page View Access `setAuthentication('v');`

_**Note**_
When using the external page view mode `(v)`, make sure to configure the external pages using the `setLinkPage($page, $style=0)` method to define


## Images
### Field that contain url to images: setImageField($field,$path,$percentage='100%',"$defaultImage="")

Change presentions of the field to an html image, to be seen in the list of records. Where field is the name of the field that we want to change to image type and path is the path to be added to the url of the image, and percentage is the % of the height of the image. defaultImage is an image to replace null and "" values

exemple:

`$table->setImageField("photo","../fotos/thumbs/",30,"noFoto.png");`

## Link to other pages
### View More Pages: setLinkPage($page,$style=0)

Stores the name (url) of the page that should be opened to show une record. Where the `$page` is the address (url) for a html page to show a record and `$style` is the way that the key value are passed. if style=0 then the url to see is url?id=keyValue. if style=1 then the url is url/keyValue

exemple:

`$table->setLinkPage("http://galeria.esmonserrate.org/public/tarefa",0);`

![](https://github.com/alfZone/tabledb/blob/main/images/seePage1.JPG)

or

`$table->setLinkPage("http://galeria.esmonserrate.org/public/tarefa",1);`

![](https://github.com/alfZone/tabledb/blob/main/images/seePage2.JPG)

### Add Calculated Fields: setCalculatedField($nameField,$sqlCalcFormula)

Adds a new calculated field, where $nameField is the name of the new field we want to add and which will result from a SQL operation, and $sqlCalcFormula is a SQL operation that can involve other fields in the table

Can be used to add fields to the table that can be displayed. For example the VAT value of a product or a substring of a text


`$table->setCalculatedField("urls1"," SUBSTRING(urls, 1, 3)");`

`$table->setCalculatedField("PriceWithVAT"," price*1.23");`

**NOTE: This method must be added before choosing the fields to be listed setFieldsActive**

### Set default values: setDefaultValue($field, $value) 

Defines a default value to be considered in a new introduction where $field is the name of the field in which we want to define an initial value and $value is the initial value to be considered

exemple: 

`$table->setDefaultValue("created_by", "$userId");`

set the userId of a loged user to be the creator of a record


### Add JS events to a field: setJSAction($field, $action) 

Set a javascript action to a field. $Field is the name of field to add a javascript action, and $action is the action you want to call

exemple:

`$tabela->setJSAction('sectionid','onClick="FilterItems(this.value);"');`

In this example we are indicating that the HTML element it becomes click sensitive and in this event it will call the FilterItems function. Function FilterItems is not include and must be provide on table template file

## Debug Mode

Introduce an enhanced debugging mechanism with the method `setDebugShow($value)`.

`setDebugShow($value)` Enable debug mode to view the SQL queries and better comprehend errors. The value is a flag that can take a value of 1 to display SQL strings or 0 to hide them.

## Multiple Deletions

The ability to delete multiple records is NOT ACTIVATED automatically. Two changes need to be made in the typical configuration.

1. Add a button to the HTML template page, with the `id="bdelm"`.

`<button type="button" class="btn btn-info" id="bdelm" data-do="dm"><i class="bi bi-file-earmark-excel-fill"></i></button>`

2. Add the option `$table->setMultiple(true);` to the configuration file so that a checkbox is displayed to the right of the action buttons for each row.



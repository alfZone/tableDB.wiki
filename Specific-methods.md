# Specific methods

## List box for externel tables or values

To enable list-type behavior for a field (e.g., a combo box during editing), use the following method:

```
setFieldList($field,$mode,$listOrSql, $hideCode=0)

```
This method transforms the specified ```$field``` into a list-type input for better user interaction.

### Parameters:

```$field``` - The name of the database field to turn into a dropdown list.

```$mode``` - Defines how the list values are loaded:
> > > 1.  — SQL (external table)
> > > 2.  — Static list of values
> > > 3.  — SQL + additional list of values

```$listOrSql``` A SQL string or a list of values, depending on the mode:
> > > 1. SQL example: ```"SELECT code, description FROM table ORDER BY description"```
> > > 2. Static list example: ```"1 => First, 2 => Second, 3 => Useful, a => Like this"```
> > > 3. SQL + list example: ```"SELECT code, description FROM table ORDER BY description|1 => First, 2 => Second"```

```$hideCode``` (Optional) If set to 1, hides the key (code) in the dropdown, showing only the value.

 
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
### Field that contain url to images 
#### s`etImageField($field,$path,$percentage='100%',"$defaultImage="")`

Transforms the specified field into an HTML image element, which will be displayed in the list of records. The `$field` parameter is the name of the field to be converted into an image type. The `$path` parameter is the path to be prefixed to the image URL. The `$percentage` parameter specifies the height of the image as a percentage, and `$defaultImage` is an image to display for null or empty values.

Example:

`$table->setImageField("photo","../fotos/thumbs/",30,"noFoto.png");`

## Link to Other Pages
### View More Pages: 
#### `setLinkPage($page,$style=0)`

Specifies the URL of the page to be opened to show a record. The `$page` parameter is the URL of the HTML page that will display the record. The `$style` parameter determines how the key value is passed in the URL. If `$style=0`, the URL will be in the format `url?id=keyValue`. If `$style=1`, the URL will be in the format `url/keyValue`.

Example:

`$table->setLinkPage("http://galeria.esmonserrate.org/public/tarefa",0);`

![](https://github.com/alfZone/tabledb/blob/main/images/seePage1.JPG)

or

`$table->setLinkPage("http://galeria.esmonserrate.org/public/tarefa",1);`

![](https://github.com/alfZone/tabledb/blob/main/images/seePage2.JPG)

## Add Calculated Fields
### setCalculatedField($nameField,$sqlCalcFormula)

Adds a new calculated field, where $nameField is the name of the new field we want to add and which will result from a SQL operation, and $sqlCalcFormula is a SQL operation that can involve other fields in the table

Can be used to add fields to the table that can be displayed. For example the VAT value of a product or a substring of a text


`$table->setCalculatedField("urls1"," SUBSTRING(urls, 1, 3)");`

`$table->setCalculatedField("PriceWithVAT"," price*1.23");`

**NOTE: This method must be added before choosing the fields to be listed setFieldsActive**

## Set Default Values
### setDefaultValue($field, $value) 

Defines a default value to be considered in a new introduction where $field is the name of the field in which we want to define an initial value and $value is the initial value to be considered

exemple: 

`$table->setDefaultValue("created_by", "$userId");`

set the userId of a loged user to be the creator of a record

If `$table->setDefaultValue` is use on a date the default values should have the format "yyyy-mm-dd" ("2025-06-14")


## Add JS events to a field: setJSAction($field, $action) 

Set a javascript action to a field. $Field is the name of field to add a javascript action, and $action is the action you want to call. It only work on the form to add/edit.

exemple:

`$tabela->setJSAction('sectionid','onClick="FilterItems(this.value);"');`

In this example we are indicating that the HTML element it becomes click sensitive and in this event it will call the FilterItems function. Function FilterItems is not include and must be provide on table template file

## Add HTML event: `setLinkJS($field, $jsCode)`

In the table used to list values you can add an html/JavaScript event, such as `onClick=action(parameters)`.
The `setLinkJS` method allows you to assign custom JavaScript code that will be triggered when a specific field is clicked.

`$field`: the name of the database field that will respond to the JavaScript event.
`$jsCode`: the  html/JavaScript event to be inserted into the field's HTML.

exemple
 
```php
$table->setLinkJS("title","onclick=seeAction(5)");
```

or

```php
$table->setLinkJS("title","onclick=seeAction(kKey)");
```

In this example, the table that list the records will listen for click events on the 'title' field and execute the seeAction funcion. 
You can pass constants, variables, or the reserved keyword kKey, which automatically passes the key value of the current record.

## Debug Mode

Introduce an enhanced debugging mechanism with the method `setDebugShow($value)`.

`setDebugShow($value)` Enable debug mode to view the SQL queries and better comprehend errors. The value is a flag that can take a value of 1 to display SQL strings or 0 to hide them.

## Multiple Deletions

The ability to delete multiple records is NOT ACTIVATED automatically. Two changes need to be made in the typical configuration.

1. Add a button to the HTML template page, with the `id="bdelm"`.

`<button type="button" class="btn btn-info" id="bdelm" data-do="dm"><i class="bi bi-file-earmark-excel-fill"></i></button>`

2. Add the option `$table->setMultiple(true);` to the configuration file so that a checkbox is displayed to the right of the action buttons for each row.

## Filter data
## setCriterion($ criterion)

You can define a WHERE condition in the SQL query by adding a criterion written as you would in the SQL WHERE clause, like attribute=value (e.g., userName='alf').
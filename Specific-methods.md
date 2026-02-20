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

## Enable/Disable summernote
## setSummernote($value) 

If $value is true, enables the summernote editor for text fields in the table. If $value is false, disables the summernote editor for text fields in the table.
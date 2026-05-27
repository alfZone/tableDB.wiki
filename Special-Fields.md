# Special fields

The class respect the sql type of the field (text, number etc). But we can suplly more information to personalise the field.

# File Upload Field

Convert a standard form field into a file upload field. This functionality enables file uploads and automatically manages file storage with timestamp-based naming.

## Function

`setFieldUpload($field,$path,$size,$method)`

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | string | The form field name to be converted to a file upload type |
| `$path` | string | The absolute server path where uploaded files will be stored (e.g., `/home/USER/public_html/PATH_TO_UPLOADER_FOLDER/`) |
| `$size` | string | Defines the size of the image as it appears in the list. By default, the value is in pixels (px), but you can also use percentages by adding the % symbol. |
| `$method` | string | is the method to upload image (POST - default or PUT) |

### Behavior

When a field is configured as an upload field:
- The field type is modified to accept file uploads
- Uploaded files are automatically saved to the specified path
- Files are renamed using the format: `{field_name}_{timestamp}`
- The original file extension is preserved

### Prerequisites

Ensure your API supports the PUT method for file uploads.

### Example Usage

```php
// Convert the 'document' field to an upload field
// Files will be saved to /home/user/public_html/uploads/
setFieldUpload('document', '/home/user/public_html/uploads/');
```

## Images
### Field that contain url to images 
#### `setImageField($field,$path,$percentage='100%',"$defaultImage="")`

Transforms the specified field into an HTML image element, which will be displayed in the list of records. The `$field` parameter is the name of the field to be converted into an image type. The `$path` parameter is the path to be prefixed to the image URL. The `$percentage` parameter specifies the height of the image as a percentage, and `$defaultImage` is an image to display for null or empty values.

Example:

`$table->setImageField("photo","../fotos/thumbs/",30,"noFoto.png");`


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
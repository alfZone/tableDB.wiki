## Specific methods
 
### setCalculatedField($nameField,$sqlCalcFormula)

Add a new calculated field, where $nameField is the name for the new field we want to add and that will result from a sql operation, and $sqlCalcFormula is a sql operation that can involve other fields in the table

Can be used to add fields to the table that can be displayed. For example the VAT value of a product or a substring of a text


$table->setCalculatedField("urls1"," SUBSTRING(urls, 1, 3)");
$table->setCalculatedField("PriceWithVAT"," price*1.23");

**NOTE: This method must be added before choosing the fields to be listed setFieldsActive**

### setDefaultValue($field, $value) 

Defines a default value to be considered in a new introduction where $field is the name of the field in which we want to define an initial value and $value is the initial value to be considered

exemple: 

$table->setDefaultValue("created_by", "$userId");

set the userId of a loged user to be the creator of a record
create the function `get_attribute_type`:

```
function get_attribute_type(){
  object=$1
  attribute=$2
  rusdc field_names $object "$attribute is not null" | grep -A10 $attribute | perl -ne 's/caisd-rest\/([^\/]+)/print($1."\n")/e';
}
```

call the function, sample:

```
$ get_attribute_type nr z_cust_org
org
```
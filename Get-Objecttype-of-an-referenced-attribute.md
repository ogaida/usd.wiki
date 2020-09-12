### Bash-Function

create the function `get_attribute_type`:

```
function get_attribute_type(){
  object=$1
  attribute=$2
  rusdc field_names $object "$attribute is not null" | grep -A10 $attribute | perl -ne 's/caisd-rest\/([^\/]+)/print($1."\n")/e';
}
```

### Example

Here i want to know, what is the objecttype of the referenced object through the nr-attribute `z_cust_org`. So i call the function like this:

```
$ get_attribute_type nr z_cust_org
org
```

### Where do i need this

if you want to update an attribute with a relation to another object like the `z_cust_org` attribute of the `nr` object. To assign the org "My Org" to the CI "MyCI" you can do the following:

```
rusdc update_ref_attr nr MyCI z_cust_org "My Org" org
```

the last parameter `org` is the objecttype of the referenced object of the `nr`-attribute z_cust_org.

### Where i do not need this

I do not need the Objecttype for attributes of type Text/String, Integer an Boolean. For example the `chg`-attribute `description` is a String. So then you update this field with 

```
rusdc update_attr chg MyCI description "my new description"
```

and not with `rusdc update_ref_attr ...` .
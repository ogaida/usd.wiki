- #### update field `customer info` set to false:

```bash
rusdc update_attr in I00001 z_cst_mail_flag 0
```

- #### bash-function for closing a changeorder

```bash
function close_change_order(){
  rusdc update_ref_attr chg $1 status "closed"
}
# call with:
close_change_order C000001
```
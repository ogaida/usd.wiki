- #### update field `customer info` set to false:

```bash
rusdc update_attr in I00001 z_cst_mail_flag 0
```

- #### bash-function for closing a ticket

```bash
function close_ticket(){
  ticket=$1
  if [ ${ticket:0:1}==C ]
  then
    rusdc update_ref_attr chg $1 status "closed"
  else
    rusdc update_ref_attr in $1 status "closed"
  fi
}
# call with:
close_ticket C000001
close_ticket I00001
```
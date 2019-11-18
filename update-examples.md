- #### add a log-comment to an incident:

```bash
echo '{
  "alg": {
    "type": {
      "@COMMON_NAME": "Log Comment"
    },
    "analyst": {
      "@COMMON_NAME": "Gaida, Oliver "
    },
    "call_req_id": {
      "@COMMON_NAME": "I00001"
    },
    "description": "my description ..."
  }
}' | rusdc create
```

- #### update field `customer info` set to false:

```bash
rusdc update_attr in I00001 z_cst_mail_flag 0
```

- #### change the `call_back_date` of ticket

```bash
rusdc update_attr in I00001 call_back_date "2019-11-12 00:00:12 +0100"
```

- #### bash-function for closing a ticket

If the ticket can not be closed, check the requirements for closing like workflows and required fields.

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
## rusdc - a client for commandline usage

### find records

```bash
$ rusdc find nr "name like 'foo%'" name,description --format mlr
name  description
foo1  foo QS
foo2  foo TEST
```

more examples under [find examples-Wikipage](https://github.com/ogaida/usd/wiki/find-examples) or in the [change_log](https://github.com/ogaida/usd/blob/master/change_log.md)

### how to find the common_name attribute?

see [here](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/business-management/ca-service-management/14-1/reference/ca-service-desk-manager-reference-commands/objects-and-attributes.html#concept.dita_d4e8dda5c6c16897f299aa43ede4abbb7f7a162e_nrObject)

the following objects have `name` as its commen_name-attribute:

```
$ wget 'https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/business-management/ca-service-management/14-1/reference/ca-service-desk-manager-reference-commands/objects-and-attributes.html#concept.dita_d4e8dda5c6c16897f299aa43ede4abbb7f7a162e_nrObject' -O object.html
$ grep 'Common Name: name' object.html | perl -ne 'print $1."\n" if (~m/(\w+) Object/);'
arcpur_rule
ca_tou
cost_cntr
country
dept
gl_code
job_func
loc
nr
opsys
org
tab
```

sym:

```
grep 'Common Name: sym' object.html | perl -ne 'print $1."\n" if (~m/(\w+) Object/);'
auto_close
aty
act_type_assoc
ca_cmpny
closure_code
cmth
symptom_code
state
crt
ctab
ctp
dcon_typ
dlgsrvr
dmn
doc_rep
fmgrp
ical_alarm
ical_event_template
imp
intfc
kwrd
mfrmod
mgsstat
nrf
options
outage_type
perscnt
position
pr_trans
prod
quick_tpl_types
rc
resocode
resomethod
response
rrf
rss
seq
sev
site
slatpl
special_handling
svc_contract
typecnt
tz
tspan
transition_type
urg
vpt
wrkshft
```

ref_num:

```
grep 'Common Name: ref_num' object.html | perl -ne 'print $1."\n" if (~m/(\w+) Object/);'
cr
in
pr
```

there are others like `chg_ref_num` for `chg` object, described [here](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/business-management/ca-service-management/14-1/reference/ca-service-desk-manager-reference-commands/objects-and-attributes/change-request-objects.html).
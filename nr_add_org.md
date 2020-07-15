Sample:

```bash
rusdc nr_add_org serverA "My Org Foo"
```

check if it is already assigned:

```bash
rusdc find lrel_oenv_orgref "nr.name like 'serverA'" org
```
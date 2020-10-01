## with ruby

`usd` is the Usd-instance-object

```ruby
    grps = usd.search("grpmem",{"fields" => "group","WC" => "member.email_address like 'my.email@whatever.com'"})
    grps.map! do |grp|
        grp["group"]["@COMMON_NAME"]
    end
    active_grps = usd.search("grp",{"fields" => "last_name","WC" => "last_name in ('#{grps.join("','")}') and delete_flag.sym = 'Active'"})
    active_grps.map! do |grp|
        grp["@COMMON_NAME"]
    end
```

## with rusdc

```bash
rusdc find grpmem "member.email_address  = 'my.email@whatever.com'" group
# check if active
rusdc find grp "last_name like 'my_group' and delete_flag.sym = 'Active'"
```
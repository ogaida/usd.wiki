- #### find incidents of a contact by email_address

```bash
rusdc find in \
"assignee.email_address = 'Oliver.Gaida@sycor.de' and status.sym in "\
"('Service pending','Work in progress.','Customer Pending','Open','Hold','Resolved')" \
ref_num,z_project,summary,status,call_back_date,affected_resource,orig_user_organization \
--format mlr
```
# Goal
- Save efforts on maintaining user/role for each application
- Role-based authorization on API
- Centralized hosting/management of user/role per application

# Data

```sql
select * from common_app;
```
app_id|	name
--|--
admission.offerletter|	offer letter generation module
event.ticketing	|event ticketing app

```sql
select * from common_role;
```

app_id	|eid	|role
--|--|--
admission.offerletter|	siulo2	|admin
admission.offerletter|	lmshek	|admin
admission.offerletter|	cwleung33|	admin
admission.offerletter|	siulo2	|dept




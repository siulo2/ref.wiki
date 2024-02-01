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

# DotNet custom role provider
- Reference here [link](https://stackoverflow.com/questions/41940905/asp-net-mvc-how-to-create-a-custom-role-provider)

the key is
```xml
<system.web>
    ...
    <authentication mode="Windows" />        
    <roleManager enabled="true" defaultProvider="AppRoleProvider">
      <providers>
        <clear/>
        <add name="AppRoleProvider" type="Security.Models.Security.AppRoleProvider" connectionStringName = "UserContext"/>
      </providers>
      ...
    </roleManager>
  </system.web>
```

# C# code
An API controller could use built-in Authorize attribute on a method:

```C#
[ApiController]
[Route("[controller]")]
public class OfferLetterController : ControllerBase
{
  [Authorize(Roles="admin")]
  public IEnumerable<OfferLetter> GetOfferLetters()
  {
    ...
  }

  [Authorize(Roles="admin,dept")]
  public OfferLetter ViewOfferLetter(int id)
  {
    ...
  }

  [Authorize]
  public OfferLetter DowloadOfferLetter(int id)
  {
    // any authenticated user could do, 
    // e.g. undefined EIDs, e.g. a student
  }

}  
```


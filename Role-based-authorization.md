When an identity is created it may belong to one or more roles. For example, John may belong to the Administrator and Editor roles while Mary may only belong to the Editor role. Roles are stored in the database in the `roles` table, and have the matching `Role` model. Roles are exposed to the developer through the `HasPermissions` trait.

You can specify which roles a user must belong to in order to perform an action, you can use the predefined `[AuthorizeRole]` attribute, using the role key as parameter.

For example, the following code limits access to any actions on the AdministrationController to users who are a member of the Administrator role:

```php
#[AuthorizeRole('Administrator')]
class AdministrationController extends Controller
{
    public function __invoke()
    {
        //
    }
}
```

Multiple roles can be specified as an array:

```php
#[AuthorizeRole(['HRManager', 'Finance'])]
class SalaryController extends Controller
{
    public function __invoke()
    {
        //
    }
}
```

The SalaryController is only accessible by users who are members of the HRManager role or the Finance role.

When multiple attributes are applied, an accessing user must be a member of **all** the roles specified.
The following sample requires that a user must be a member of both the PowerUser and ControlPanelUser role:

```php
#[AuthorizeRole('PowerUser')]
#[AuthorizeRole('ControlPanelUser')]
class ControlPanelController extends Controller
{
    public function __invoke()
    {
        //
    }
}
```

Access to an action can be limited by applying additional role authorization attributes at the action level:
```php
#[AuthorizeRole(['Administrator', 'PowerUser'])]
class ControlAllPanelController extends Controller
{
    public function setTime() {
        //
    }

    #[AuthorizeRole('Administrator')]
    public function shutDown() {
        //
    }
}
```
In the preceding `ControlAllPanelController` controller:
* Members of the `Administrator` role or the `PowerUser` role can access the controller and the `setTime` action.
* Only members of the `Administrator` role can access the `shutDown` action.

A controller can be locked down but allow anonymous, unauthenticated access to individual actions:
```php
#[Authorize]
class Control3PanelController extends Controller
{
    public function setTime() {
        //
    }

    #[AllowAnonymous]
    public function login() {
        //
    }
}
```
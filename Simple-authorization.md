Authorization is controlled by a set of standard [attributes](https://www.php.net/manual/en/language.attributes.php) (though you may decide to extend them with custom ones), and the various parameters that can be used with them. In its most basic form, applying the `[Authorize]` attribute to a controller, action or Closure, limits access to that component to authenticated users.


The following code snippet limits access to the `AccountController` to authenticated users:

```php
#[Authorize]
class AccountController extends Controller
{
    public function requiresAuth()
    {
        //
    }

    public function requiresAuthAsWell()
    {
        //
    }
}
```

If you want to apply authorization to an action rather than the controller, apply the `[Authorize] attribute to the action itself:

```php
class AccountController extends Controller
{
    public function login()
    {
        //
    }

    #[Authorize]
    public function logout()
    {
        //
    }
}
```

You can also use the `AllowAnonymous` attribute to allow access by non-authenticated users to individual actions. For example:

```php
#[Authorize]
class AccountController extends Controller
{
    #[AllowAnonymous]
    public function login()
    {
        //
    }

    public function logout()
    {
        //
    }
}
```

This would allow only authenticated users to the `AccountController`, except for the Login action, which is accessible by everyone, regardless of their authenticated or unauthenticated / anonymous status.

> **Note:** `[AllowAnonymous]` bypasses all authorization statements. If you combine `[AllowAnonymous]` and any `[Authorize]` attribute, the `[Authorize]` attributes are ignored. For example, if you apply `[AllowAnonymous]` at the controller level, any `[Authorize]` attributes on the same controller (or on any action within it) is ignored.
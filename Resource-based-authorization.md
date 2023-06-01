Authorization approach depends on the resource. For example, only the author of a document is authorized to update the document. Consequently, the document must be retrieved from the data store before authorization evaluation can occur.

Attribute evaluation occurs before data binding, so declarative authorization with an `#[Authorize]` attribute doesn't suffice. Instead, you can invoke a custom authorization method — a style known as _imperative authorization_.\

# Use imperative authorization

Authorization is implemented as an `IAuthorizationService` service and is registered in the service container in the service provider. The service is made available via dependency injection application-wide.

For example, it can be injected in a controller:
```php
<?php
namespace App\Http\Controllers;

use Codestage\Authorization\Contracts\Services\IAuthorizationService;
use Illuminate\Contracts\Auth\Guard;

class DocumentController
{
    /**
     * DocumentController constructor method.
     *
     * @param IAuthorizationService $_authorizationService
     * @param Guard $_authManager
     */
    public function __construct(
        private readonly IAuthorizationService $_authorizationService,
        private readonly Guard $_authManager
    ) {
    }
}
```

IAuthorizationService has two methods: one accepting the resource and the policy and the other accepting the resource and a list of requirements to evaluate.
```php
    /**
     * Check if the current user can access an action behind the given {@link $policy}.
     * 
     * @param TResource|null $resource
     * @param IPolicy|class-string $policy
     * @return bool
     * @throws BindingResolutionException
     */
    public function authorizePolicy(mixed $resource, IPolicy|string $policy): bool;

    /**
     * Check if the current user can access an action behind the given {@link $requirements}.
     * 
     * @param TResource|null $resource
     * @param iterable<IRequirement> $requirements
     * @return bool
     */
    public function authorizeRequirements(mixed $resource, iterable $requirements): bool;
```

In the following example, the resource to be secured is loaded into a custom Document object. The `authorizePolicy` method is then invoked to determine whether the current user is allowed to edit the provided document. A custom "EditDocumentPolicy" authorization policy is factored into the decision. See [Custom policy-based authorization](https://github.com/Codestagero/laravel-authorization/wiki/Policy-based-authorization) for more on creating authorization policies.

```php
<?php

    /**
     * Edit the document.
     *
     * @param int $documentKey
     * @return Response
     * @throws AuthenticationException
     * @throws AuthorizationException
     * @throws BindingResolutionException
     */
    public function __invoke(int $documentKey): Response
    {
        $document = Document::query()->findOrFail($documentKey);
        if ($this->_authorizationService->authorizePolicy($document, ActOnDocumentPolicy::class)) {
            return new Response();
        } else if ($this->_authManager->check()) {
            throw new AuthorizationException();
        } else {
            throw new AuthenticationException();
        }
    }

```

# Write a resource-based handler
Writing a handler for resource-based authorization isn't much different than [writing a plain requirements handler](https://github.com/Codestagero/laravel-authorization/wiki/Policy-based-authorization#requirement-handlers). Create a custom requirement class, and implement a requirement handler class. For more information on creating a requirement class, see [Requirements](https://github.com/Codestagero/laravel-authorization/wiki/Policy-based-authorization#requirements).

The handler class specifies both the requirement and resource type and implements the `IResourceRequirementHandler` interface. For example, a handler utilizing a SameAuthorRequirement and a Document resource follows:

```php
<?php
/**
 * @implements IResourceRequirementHandler<SameAuthorRequirement, Document>
 */
class SameAuthorRequirementHandler implements IResourceRequirementHandler
{
    /**
     * SameAuthorRequirementHandler constructor method.
     *
     * @param Guard $_authManager
     */
    public function __construct(
        private readonly Guard $_authManager
    ) {
    }

    /**
     * @inheritDoc
     */
    public function handle(mixed $requirement, mixed $resource): bool
    {
        return !strcmp($this->_authManager->id(), $resource->user_id);
    }
}
```

```php
<?php
#[HandledBy(SameAuthorRequirementHandler::class)]
class SameAuthorRequirement implements IRequirement
{
}
```

In the preceding example, imagine that SameAuthorRequirement is a special case of a more generic SpecificAuthorRequirement class. The SpecificAuthorRequirement class (not shown) contains an id property representing the id of the author. The id property could be set to the current user.
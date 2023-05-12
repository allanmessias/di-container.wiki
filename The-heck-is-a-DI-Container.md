# WTF is a DI Container and how Laravel and Symfony does all this magic

### First we need to understand what is Dependency Injection: 
This article sums it up: [Dependency Injection and Service Container in Laravel](https://www.codemag.com/Article/2212041/Dependency-Injection-and-Service-Container-in-Laravel)

But this quote is even better: 
> Dependency injection is a programming technique that allows you to decouple your software components from each other.

A tight coupled class it's really hard to unit test, since it's instantianting it's own dependencies inside the constructor method, so we're not passing what it needs to begin it's building process. 
Let's see an example:
```php
class InvoiceController extends Controller
{
    protected PaymentService $paymentService;

    public function __construct()
    {
        $this->paymentService = new PaymentService();
    }
}
```

The class InvoiceController, it's creating inside of it's building process the paymentService. This is hard to test, because we can't really mock the paymentService calls and expect the results, we need to depend to the real object. But for large scale applications, doing something like this: 

```php
class InvoiceService
{
    public function __construct(
      protected PaymentService $paymentService) { }
}
```
Would totally blow things up! Imagine we need to do this for a thousand requests, it would be a service objects being created for dealing with the same thing. This is a really bad use case. Even so, if the object needs 2 or more dependencies, it would be really hard to create 'em, because if an object needs another object, and this object needs another object, and this object... it's an **objectception**, like a russian doll.

That's why we need:
### IoC container/dependency injection
The IoC container / dependency injection will invert the control flow. Instead the object instantiating it's own dependency, the container will do it for him, it's really handful. 

For implementing a dependency injection container, we need to rely on the Four Major Roles in Dependency Injection! For this, i'll quote the arcticle linked above:
> * The **service **you want to use, such as a payment service or an email service.
>  * The **client **that uses the service. This is the class that you'll inject the service into.
>  * An **interface **that's used by the client and implemented by the service. This is optional. You can inject a 
    concrete class without an interface. But by injecting an interface, you get the chance to swap out concrete 
    implementations at runtime.
> * The **injector **creates a service instance and injects it into the client. This is usually known as a dependent 
   injection container. Its responsibility is to manage object instantiation and keep track of their 
   dependencies.

## How Laravel and Symfony does all this magic (they're not equal, but kinda similar)

Laravel comes with a Service Container that's responsible for managing dependencies in the application and injecting them wherever needed. 

So, the container has the ability to **bind** classes and interfaces and at the same time has a feature known as [Zero Configuration Resolution](https://laravel.com/docs/9.x/container#zero-configuration-resolution) that resolves dependencies without registering them. 

> Service container is a Laravel service that allows you to tell Laravel how an object or class needs to be constructed and then Laravel can figure it out from there.

Let's look at a **Simple Dependency Injection**: 
```php
public class PaymentService
{
    public function doPayment ()
    {
        // ...
    }
}

class PaymentController extends Controller
{
    public function __construct (protected PaymentService $paymentService)
    {

    }

    public function payment ()
    {
        // $paymentService
    }
}
```

So, we have two classes here: 
`PaymentService` and `PaymentController`. The PaymentService class will be responsible for dealing with business rules, such as payments, checkout and everything. Like the `doPayment()` method.
The `PaymentController` will be responsible for trafficking the data through the web, like process data and pass them to views or another requests. 

The Service Container will look up at this dependency and say "Hey, it's only one dependency, I can do that, i'll resolve this real quick and give back an object for you to work with", it's simple like registering the class in HashMap and getting it by the name, something like:

```php
$container = new Container();
$container->register('myClass', fn() => new myClass());

$container->get('myClass')
```

So, the `$container->register` method will register the instance of myClass in an HashMap of instances, something like:

```php
public function register(string $class, callable $callable): void
{
   $this->instances[$class] = $callable;
}
```
But if we go further down the road, we'll see that actually dependecies needs other dependencies to be created. Imagine if the `PaymentService` needs a `Customer` class to do the operations, now the code would look something like this:

```php
public class PaymentService
{
    public function __construct (protected Customer $customer){ }

    public function doPayment ()
    {
        // ...
    }
}

class PaymentController extends Controller
{
    public function __construct(protected PaymentService $paymentService)
    {

    }

    public function payment ()
    {
        // $paymentService
    }
}
```
So, Laravel needs more instructions to be able to instantiante both dependencies and give you the objects to work with. Something like this:
```php
public function register()
{
    $this->app()->bind(PaymentService::class, function() {
        return new Customer('foo');
    }
);
```

This piece of code will bind the new instance inside the PaymentService class, providing you the object you need for work. Then, when the `PaymentController` it's called, it'll check to see whether the binding has been done and the instance exists, if it does, it returns it. 

### And when we have Multiple Concrete Implementations? 

Often, we need to connect multiple implementations for such service work. Let's say something like this: 
```php
interface PaymentGateway
{
    public function doPayment ();
}

class PaypalGateway implements PaymentGateway
{
    public function __construct (protected string $secretKey) { }

    public function doPayment ()
    {

    }
}

class StripeGateway implements PaymentGateway
{
    public function __construct (protected string $secretKey) { }

    public function doPayment ()
    {

    }
}

class PaymentController
{
    public function __construct (
        protected PaymentGateway $paymentGateway) { }

    public function __invoke (Request $request)
    {
        // ...
    }
}

$this->app()->bind(PaymentServiceContract::class, function () {
    if (request()->gateway() === 'stripe') {
        return new StripeGateway('123');
    }

    return new PaypalGateway('123');
});
```
For something like this, the Controller is needing the PaymentGateway, which is an Interface in which payment service will implement, so we're getting their reference by abstraction, not implementation. You can guide Laravel Service Container to return an instance of `PaymentGateway` based on a request parameter named **gateway**. If it has a value named **stripe** it will return the `StripeGateway` instance, otherwise, will return the `PaypalGateway`

For such thing, it makes easier to unit test the application, since we can unit test every component separately and mock the dependency once one it's fully tested
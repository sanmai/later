[![Latest Stable Version](https://poser.pugx.org/sanmai/later/v/stable)](https://packagist.org/packages/sanmai/later)
![CI](https://github.com/sanmai/later/workflows/CI/badge.svg)
[![Coverage Status](https://coveralls.io/repos/github/sanmai/later/badge.svg?branch=main)](https://coveralls.io/github/sanmai/later?branch=main)
[![Type Coverage](https://shepherd.dev/github/sanmai/later/coverage.svg)](https://shepherd.dev/github/sanmai/later)

This rigorously tested fully-typed library just works. It neither defines nor throws any exceptions.

# Install

```
composer require sanmai/later
```

The latest version requires PHP 7.4 or greater.

# Use

To use this pattern you need a generator function, yielding a single item of type you want to produce lazily. Pass it to `later()`, a static wrapper returning a `Deferred` object:

For example:

```php
use function Later\later;

$deferred = later(function () {
    $deepThought = new DeepThought();
    $deepThought->solveTheQuestion();

    yield $deepThought;
});
```

And then call `get()` when needed, as many times as needed:

```php
$deferred->get()->getAnswer(); // 42
$deferred->get()->getAnswer(); // same 42
```

Using a generator instead of a traditional callback comes with a major benefit: any generator is guaranteed by the language to be used exactly once. You can be sure that it won't be called twice.

But that's not all: read on.

## No Callbacks Required

Making a closure generator on the spot isn't always convenient. And not to say these closures are much different from all-too-familiar callbacks. Not at all different from the looks of them.

The power of this pattern is in its ability to make use of any function, previously returning a single value, without any need for any additional callbacks or closures.

Consider this diff:

```diff
 private function makeFooBar()
 {
    //...

-    return $foo;
+    yield $foo;
 }
```

After adding `Later\lazy` to the mix:

```diff
 use function Later\lazy;

 public function __construct()
 {
-    $this->fooBar = $this->makeFooBar();
+    $this->lazyFooBar = lazy($this->makeFooBar());
 }

 public function usesFooBar()
 {
     if ($fooBarReallyRequired) {
-        $this->fooBar->getResult();
+        $this->lazyFooBar->get()->getResult();
     }
 }
```

We can see, this simple, single-line, change in the original method freed our program from creating things it may not need, postponing this process until the last moment, while also avoiding any use of callbacks.

## Type Transparency

The library is completely typed. [PHPStan](https://github.com/phpstan/phpstan), [Psalm](https://github.com/vimeo/psalm), and [Phan](https://github.com/phan/phan) are all routinely supported.

To use this capability it is recommended to declare a variable holding this object as `\Later\Interfaces\Deferred<Type>`.

In this example it will be `Deferred<DeepThought>`:

```php
use Later\Interfaces\Deferred;
use function Later\lazy;

final class HyperIntelligentMice
{
    /** @var Deferred<DeepThought> */
    private $supercomputer;

    public function __construct(DeepThought $deepThought)
    {
        $this->supercomputer = lazy(self::updateDeepThought($deepThought));
    }

    /** @return iterable<DeepThought> */
    private static function updateDeepThought(DeepThought $deepThought): iterable
    {
        $deepThought->solveTheQuestion();

        yield $deepThought;
    }

    public function getAnswer(): int
    {
        return $this->supercomputer->get()->getAnswer();
    }
}
```

Following this approach, a static analyzer or IDE will be able to understand what is called, and what is returned.

### Proxy Syntax

The library supports convenient proxy syntax for accessing methods and properties directly from the deferred object:

```php
/** @var \Later\Interfaces\Deferred<DeepThought> $deferred */
$deferred->getAnswer(); // 42
$deferred->answer;      // 42
```

With the explicit type IDEs such as PhpStorm can autocomplete proxied members.

## Eager Execution

What if a program calls for `Deferred` object, but lazy evaluation is not required? For example, because a result is already available being loaded from a cache.

No problem, there's a function for this:

```php
use function Later\now;

$deferred = now($result);
$deferred->get(); // returns $result
```

This deferred-but-not-deferred object implements the same interface, and can be used anywhere where a normal `Deferred` object would go.

## Failures Are Cached

A common way to compute a value on first use is the null coalescing assignment:

```php
private function rates(): RatesClient
{
    return $this->rates ??= $this->connectToRatesApi();
}
```

If `connectToRatesApi()` throws, nothing is cached, and the next call to `rates()` tries again. In a loop, each iteration makes a new call to a service that already fails, and each call waits for its own timeouts and retries:

```php
foreach ($orders as $order) {
    $this->rates()->convert($order); // one more failing call per order
}
```

A `Deferred` object runs its generator once. If the generator throws, each later call to `get()` throws the same exception immediately, without a new call:

```php
$this->rates = lazy($this->connectToRatesApi()); // now yields the client

foreach ($orders as $order) {
    $this->rates->get()->convert($order); // one call in total
}
```

The same applies to `null`: `??=` cannot cache `null` and computes it again on each access, but a `Deferred` object caches `null` as any other value.

| If the computation | `??=`                     | `Deferred`                      |
| ------------------ | ------------------------- | ------------------------------- |
| throws             | runs again on next access | throws the same exception again |
| returns `null`     | runs again on next access | returns the cached `null`       |

The cache is per object. It does not prevent calls from other processes, such as other PHP-FPM workers. In a long-running process, such as a queue worker, a failed `Deferred` object continues to throw until you discard it, even after the service recovers. Create `Deferred` objects for each request or job, not for each process.

To try again, create a new `Deferred` object. The exception is the same instance each time, so its stack trace shows the first failure.

# Writing Tests

The underlying `Deferred` object is fairly lax about input types. It will be happy to accept any `iterable`, not just generators.

This makes it super easy to use in mocks:

```php
use function Later\lazy;

$this->lazyDependency = lazy([
    $myDependency,
]);
```

Yet for constant and already-known answers best to use a non-deferred variant:

```php
use function Later\now;

$this->lazyDependency = now($myDependency);
```

And that's it. No need to go through loops assembling closures and whatnot.

If nothing else, one can make a common mock for it:

```php
$deferredMock = $this->createMock(\Later\Interfaces\Deferred::class);
$deferredMock
    ->expects($this->once())
    ->method('get')
    ->willReturn($myDependency)
;
```

# API Overview

| Method          | Takes                        | Returns                         |
| --------------- | ---------------------------- | ------------------------------- |
| `Later\lazy()`  | `iterable<T>`                | `\Later\Interfaces\Deferred<T>` |
| `Later\later()` | A generator callback for `T` | `\Later\Interfaces\Deferred<T>` |
| `Later\now()`   | `T`                          | `\Later\Interfaces\Deferred<T>` |

# Core Concepts
We have
* Observable
* ObservableValue = Observable + get()
  * get() returns the latest (cached) value. If no value exist, returns null. It never throws.
* Property = ObservableValue + set()
  * set() can have side effects, and throw if a value is refused.
* Observer


* Dispatcher = helper to send data to Observable(Value)
## Binding
```
b = a.map(v -> 42 / v)
```
Mapper will be called async on each update of ``a``. The derived values can be observed in ``b``. If mapper throws, exception will be propagated downstream to ``b``. Like any ObservableValue, ``b`` internally caches the latest value and returns it on ``b.get()`` (an exception will not update this value).
```
b = a.filter(v -> 42 == v)
```
Filter method will be called async on each update of ``a``. If it returns true, the update will be propagated to ``b``. If mapper throws, exception will be propagated downstream to ``b``. Like any ObservableValue, ``b`` internally caches the latest value (which passed the filter) and returns it on ``b.get()``.


When we bind:
```
Observable<T> a = service.provideObservable();
Property<? super T> b = someProperty();
Bindings.bind(b).to(a).withExceptionHandler(...);
```
is equivalent to ``a.subscribe(b::set)``. It is not guaranteed that ``b`` will always have the same value as ``a``, as ``b.set()`` can throw to refuse updates. As any subscription, ``b.set()`` is invoked asynchronously.

Draft for bidirectional bindings:
```
Property<T> a = service.provideProperty();
Property<T> b = someProperty();
Bindings.bind(b).bidirectionally().to(a);
```
is ~equivalent to ``a.subscribe(b::set)`` and ``b.subscribe(a::set)`` with some mechanism to resolve cycles.


```
Property<T> a = service.provideProperty();
Property<T> b = a.mapBidi(v -> v - 0, v -> v + 42)
b.set(0)
// assert(aToB(bToA(v)) == v)
// >> a.set(bToA(v))
// >> a propagates update of 42
// >> b propagates update of 42 ?!?

```
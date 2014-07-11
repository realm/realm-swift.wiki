Lately we have had quite a few discussions on design of our API, so I thought that I would write down my thoughts on the matter so we could discuss it and come up with some clear guidelines.

## Method calls should express intent rather than action

When most developers design API's, they go for the "swiss army knife" of method design. The generally aim for as few methods as possible that are composable to do any action. In general this is a good approach as it makes for a very flexible interface that can adapt future use cases beyond what the developer could predict.

The problem comes when these methods are not accompanied with simplified methods for the most common use cases. This causes two problems. First that it makes it harder for the developer to find the right methods to use, and second that the result does not clearly express the intent of the code.

There are two design patterns that I think indicate bad (action rather than intent driven) API design:
* Dummy values
* Forced method composition

## Beware of dummy values

A very usual pattern is to use argument values of `nil`, `NULL` or empty dicts or arrays to indicate special behavior. The problem with this is that it is not necessarily obvious to the reader what goes on, and the only way they can really find out is to read the documentation.

Here is an example of this in our current API:

```obj-c
// create object with default values
EmployeeObject *employee = [EmployeeObject createInRealm:realm withObject:@{}];
```

Here the user wants to create an object with default values, but is forced to give a dummy arguement. Not only are they explicitly _not_ wanting to create it _with an object_, they also suddenly have to think about whether to use `@{}`, `@[]` or `nil` to indicate that they just want default values. It is also not clear from reading the code what their intent is. A later reader may have no idea what happens when you use the dummy value, and hovering over the method to get the single line description is not likely to make it much clearer. They actually have to open the documentation to be sure.

The alternative is to (also) offer a simplified version of the method for this common use case:

```obj-c
// create object with default values
EmployeeObject *employee = [EmployeeObject createWithDefaultValuesInRealm:realm];
```

This clearly just creates the object, without involving any outside values in the creation. And if the you hoover over the method it will tell you that it creates an object with default values.

Note that this would not mean that you would remove the ability to give a dummy value to the original method. That is still very useful in cases where you want to control the behavior programmatically (like based on user input). But when the user has a clear intent, he should never have to use dummy values to indicate it.

## It should not be a puzzle

This means that users should not be forced to compose multiple methods together to do a simple thing (especially not one that you have to do often).

An example of this is deletes. Today we only have a single method to delete objects:

```obj-c
- (void)deleteObject:(RLMObject *)object;
```

Again, in principle you can build anything from this by somehow creating lists of the objects you want to delete and then deleting them one at a time. But it does mean that if a user want to do a specific task like deleting all objects of certain type or with a certain property value, they will have to find out how to compose messages and write quite a bit of code to do it.

For the users it should not be like a puzzle where they have to find just the right combination of methods to do a simple thing. It would be much better to have a family of methods that allows them to directly express their intent:

```obj-c
- (void)deleteObject:(RLMObject *)object; // we have this
- (void)deleteObjects:(id)objects; // should take RLMArray or NSArray of RLMObjects
- (void)deleteObjectsOfClass:(NSString *)className where:(id)predicate, ...;
- (void)deleteAllObjectsOfClass:(NSString *)className;
```

Even better might be to have the methods directly on the objects and classes:

```obj-c
// RLMObject
+ (void)delete;
- (void)deleteAll;
- (void)deleteObjectsWhere:(id)predicate, ...;

// RLMArray
+ (void)deleteAll; // this is distinct from `removeAllObjects`, which only remove the reference to the objects
+ (void)deleteObjectsWhere:(id)predicate, ...;
```

This is not only important for usability, but also for performance. The more clearly we can understand the intent of the user, the more we can optimize the underlying implementation. In the case of deletes, we really don't want to have to instantiate all the objects before we delete them (as would be needed with the current api). If the methods take a query or object class directly, we can pass that to the core engine, and delete all objects without ever having to instantiate any of them (which is a massive performance win).

### JP's notes on deletion API's

I'd much rather see more use of composition here. Consider only have a single `- (void)delete;` method on both `RLMObject` and `RLMArray`. This would mean that every time users want to perform operations on a filtered set of objects, they always just call `RLMObject +objectsInRealm:withPredicate:`.

```objc
// Delete a single object
Dog *dog = [Dog new];
dog.delete;

// Delete all objects of a type
[[Dog allObjects] delete];

// Delete a filtered set of objects
[[Dog objectsInRealm:realm withPredicateFormat:@"dog.name contains 'x'"] delete];
```

## Avoid boilerplate code

The main principle is that if we can see that users are writing the same code again and again, we should find ways to simplify it for them, and if we can find ways to do it that make their intent more clear we should do it, even if it takes adding more support methods

## Have sensible (but opinionated) defaults

This also comes up with our discussions about default values. If we can see that the users 99% of the time will choose zeroes and empty strings as default values, we should just always default to that, while giving them the option to override it for the rare cases where they need to default to other values.

In general we should make sure to always have sensible defaults so that things just works, and if those defaults don't match what the user needs they should be able to specify their own behavior.
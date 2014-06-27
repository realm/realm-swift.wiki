### Introduction

RLMArray is the container type used in the Realm apis. It was designed to have an interface similar to NSMutableArray to simplify its use as much as possible. Currently RLMArrays are used to represent a results set returned from a query or when getting all objects of a particular type. RLMArrays are also used to store collections of objects as a property of a model object.

### RLMArrays are typed

Unlike NSArray/NSMutableArray which can hold any NSObject, each RLMArray instance is limited to holding a single type of object. The object class each instance holds can be queryed by checking the ```objectClassName``` property.

When getting and RLMArray back from a query, the ```objectClassName``` property will already be set to the type of object the RLMArray instance holds.

When using an RLMArray as a property on a model object, you are required to specify the type of object it holds in the object interface as follows:
```
@property RLMArray<ObjectType> *arrayOfObjectType;
```

Before using ObjectType as shown, you first need create a protocol for ObjectType
```
RLM_ARRAY_TYPE(ObjectType)
```
which expands to:
```
@protocol ObjectType <NSObject>
@end
```
If this protocol is defined in the same place ObjectType is declared, it can be reused for all classes which need an RLMArray of ObjectType.

### RLMArrays scale to very large data sets

Unlike a regular NSArray which holds existing instances of objects, RLMArray creates instances of the objects it holds on demand. This allows you to have an RLMArray which holds many more objects than would otherwise fit into memory.

### RLMArray limitations and bugs

Due to current limitations, not all methods on RLMArray instances work under all conditions. The issues below are being worked on and will be resolved in a future release:
* Mutations are not currently supported on RLMArray instances returned from object queries and enumerations. Attempting to add or remove objects to RLMArray instances obtained from queries will cause an exception to be thrown.
* RLMArrays can't currently be created manually or individually persisted. You can currently only retrieve RLMArray instances by accessing RLMArray properties of RLMObjects or by querying/enumerating objects through one of the query apis. In the future we hope to support standalone creation and persistence of RLMArrays.
* The contents of RLMArrays returned from queries change across transaction boundaries if the set of objects matching that query change. This is not the intended behavior - we would like the contents of an RLMArray to be fixed once returned from a query - due to the way TableViews are implemented in core this is not yet possible and will need to be fixed in the future. For now, users will have to update their ui after every transaction that may change an RLMArray used to back a ui element - if users fail to do this it's likely that their data and ui could end up in an inconsistent state causing crashes and other issues. 
* The query apis are not supported on RLMArray properties on objects not yet added to a Realm - once an object is added to a realm, the RLMArray instance returned will become query-able.

### Upcoming: RLMResults?

In the future, we would like to introduce a new class that will always contain up-to-date query results and will be immutable. It will function as an alternative to RLMArrays once they are static and mutable, for people who want to use a reactive programming pattern.
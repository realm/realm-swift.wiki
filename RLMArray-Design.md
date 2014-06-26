### Introduction

RLMArray is the container type used in the Realm apis. It was designed to have an interface similar to NSMutableArray to simplify its use as much as possible. Currently RLMArrays are used to represent a results set returned from any query or object enumeration calls to a realm or object type, and are used to store collections of objects as a property of a model object.

### RLMArrays are typed

Unlike NSArray/NSMutableArray which can hold any NSObject, each RLMArray instance is limited to holding a single type of object. The object class each instance holds can be querying by checking the ```objectClassName``` property.

When using an RLMArray as a property on a model object, you are required to specify the type of object it holds in the object interface as follows:
```
@property RLMArray<ObjectType> *arrayOfObjectType;
```

### RLMArray limitations

Due to current limitations, not all methods on RLMArray instances work under all conditions. The issues below will be resolved in a future release:
* Mutations are not currently allowed on RLMArray instances returned from object queries and enumerations.
* RLMArrays can't be manually created. You can only retrieve RLMArray instances by accessing properties of RLMObjects or by querying or enumerating objects.


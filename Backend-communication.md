# Backend communication

Today, many apps communicate with a server backend using [REST](http://en.wikipedia.org/wiki/REST) interface. Moreover, [JSON](http://www.json.org) is used as data format. Even with the planned replication feature within Realm/TightDB we must support the integration of apps with 3rd party services.

The purpose of the present design document is to discuss the possibilities to enable backend communication within the context of our Objective C binding. One can argue that the backend integration can be split in two independent sub projects: first, the communication with the backend server using HTTP and REST. Second, the format used to communicate the data between the app and the backend. 

## Network

REST is typically using HTTP (and HTTPS) to send and receive data over the internet. A full REST interface is a very large project. 3rd party frameworks like [RESTKit](http://www.restkit.org) exist. In general we should avoid depending on frameworks than Apple's official supported framework. 

If we set the bar a bit lower the `NSURLConnection` can be used to fetch (`GET`) and send (`POST`) data from and to the backend server. Using `NSURLConnection` is probably an acceptable solution to begin with.

## Data

If we assume that JSON is used by most APIs at backend servers we must be able to convert a JSON string to a set of `RLMObject`s (the new object store). The `initWithRealm` selector is designed to create `RLMObject`s from data fetched from a backend server (notice the `JSONString` parameter).

Today, the core library has a method (both the `Table` and `TableView` classes) named `to_JSON` which can generate a JSON string representation. These methods are probably not useful in the general cases, as properties of a `RLMObject` will not have a one-to-one mapping properties names and JSON keys.

3rd party frameworks like [Mantle](https://github.com/Mantle/Mantle) and [Overcoat](https://github.com/gonzalezreal/Overcoat) solve the mapping problem by letting the user implement a mapping protocol (see https://github.com/Mantle/Mantle/blob/master/Mantle/MTLJSONAdapter.h for Mantle).

Instead of depending on 3rd party frameworks we should support the user in declaring a bijective mapping between property names and JSON keys. The mapping should not have to be a perfect bijective mapping. Within the new object store (`RLMObject`) it is possible to mark properties as transient by implementing the `ignoreProperties` selector.

The user/app developer can craft the mapping by implementing a protocol. The name `RLMJSONSerialization` reminds of the name used by Mantle than app developers can easily begin to use it. Moreover, Mantle lets the user implement the selectors `JSONKeyPathByPropertyKeys` (mapping from property names to JSON keys) and `JSONTransformerForKey` (non-standard serialisation of an object's property values).

## Example

Let's look at an example on objects which are added from a backend server. The backend server can provide data about users in JSON:

    { 'first_name' : 'Joe',
      'last_name'  : 'Smith',
      'shoe_size'  : 42
    }

First we declare a class for our objects:

    @interface Person : RLMObject <RLMJSONSerializing>
    @property (nonatomic, copy) NSString *firstName;
    @property (nonatomic, copy) NSString *lastName;
    @property (nonatomic, copy) NSNumber *shoeSize;
    @end
 
And we must implement selector to translate JSON keys to property names:

   @implementation Person

    + (NSDictionary *)JSONKeyPathsByPropertyKey {
        return @{
          "firstName": "first_name",
          "lastName" : "last_name",
          "shoeSize" : "shoe_size"
       }
    }

  @end

The usage of the `Person` class is:

    NSString *response = [NSURLConnection sendSynchronousRequest ...]; // get a JSON response from the backend server
    RLMRealm *realm = [RLMRealm defaultRealm];
    Person *user = (Person *)[[Person alloc] initInRealm:realm withJSONString:response];

New users (instances of `Person`) can be created and send to the backend server (we should probably provide it on `RLMArray` level too): 

    RLMRealm *realm = [RLMRealm defaultRealm];
    RLMArray *users = [realm objectsWhere: ...];
    for (RLMObject user in users) { 
        NSMutableURLRequest *request = [NSURLRequest requestWithURL: ... ];
        request.HTTPMethod = @"POST";
        [request setValue:@"application/xml; charset=utf-8" forHTTPHeaderField:@"Content-Type"];
        NSString *stringData = [user asJSONString];
        NSData *requestBodyData = [stringData dataUsingEncoding:NSUTF8StringEncoding];
        request.HTTPBody = requestBodyData;
        NSURLConnection *conn = [[NSURLConnection alloc] initWithRequest:request delegate:self];
    }

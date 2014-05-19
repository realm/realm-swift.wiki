```obj-c
#import <Realm/Realm.h>

// Define the model
@interface Person : RLMObject
@property NSString         *name;
@property int               age
@property RLMArray<Person> *friends;
@end

- (void)myMethod {
    Realm *realm = [Realm defaultRealm];
    
    // Find every person with more than 5 friends
    RLMArray<Person> *result = [Person where:@"friends.count > 5"]:

    // Iterate over all persons in result, while doing aggregates
    // over their friends list
    for (Person *p in result) {
        Person *oldest = [p.friends objectWithMaxValueInProperty:@"age"];
        int averageAge = [p.friends averageOfProperty:@"age"];
        
        NSLog(@"For %@ the average age of the friends is %d", p.name, averageAge);
        NSLog(@"and the oldest friend is %@", oldest.name);
    }

    // You can iterate directly over queries for nice one-liners
    for (Person *teen in [Person where:@"age < 18"]) {
        NSLog(@"%@ is %d years old", teen.name, teen.age);
    }
    
    // Make changes with full ACID transactions
    [realm beginWriteTransaction];
    {
        Person john = [Person lookup:@"name = 'John'"];
        Person tim  = [Person lookup:@"name = 'Tim'"];
    
        // Make Tim a friend of John
        [john.friends addObject:tim];
    }
    [realm commitWriteTransaction];
}
```

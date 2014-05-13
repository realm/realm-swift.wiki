### Table of Contents  
[Initiating migration](#initiating)<br>
[New properties and methods on RLMRealm](#new_properties)<br>
[RLMMigration Protocol](#migration_protocol)<br>
[Implementing RLMMigration Protocol](#implementing_protocol)
<br>
<br>
<br>
<a name="initiating"/>
#### Initiating migration
The migration process begins at `application:didFinishLaunchingWithOptions:` when `ensureSchemaVersion:withMigration:` is called
``` objc
//////////////////
// AppDelegate.m
//////////////////

static NSString * const kCustomRealmPath = @"foo.realm"; 

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{   
    // Use Case #1
    [RLMRealm ensureSchemaVersionForDefaultRealm:3 withMigration:[MyMigrationDelegate new]];

    // Use Case #2: Custom Realm
    // [RLMRealm ensureSchemaVersion:124123 realmPath:kCustomRealmPath withMigration:[MyMigrationDelegate new]];
}
```
<br>
<a name="new_properties"/>
#### New properties and methods on RLMRealm
There will be a new property and method added to RLMRealm in order for Migrations to work as proposed.
``` objc
//////////////////
// RLMRealm.h
//////////////////

/**
 This property gets set from a hidden RLMTable when this object is created or migrated.
*/
@property (nonatomic, assign, readonly) NSUInteger schemaVersion;

/**
 `RLMRealm` class will compare `schemaVersion` passed to version in hidden `RLMTable` at `path`. If versions do not
 match, then `migration` is called to perform migration.
*/
+ (void)ensureSchemaVersion:(NSInteger)schemaVersion realmPath:(NSString *)realmPath withMigration:(id<RLMMigration>)migration;

/**
 `RLMRealm` class will compare `schemaVersion` passed to version in hidden `RLMTable` for `defaultRealm` path. If versions do not
 match, then `migration` is called to perform migration.
*/
+ (void)ensureSchemaVersionForDefaultRealm:(NSInteger)schemaVersion withMigration:(id<RLMMigration>)migration;
```
<br>
[WIP] Here is the implementation draft for `ensureSchemaVersion:withMigration:` in RLMRealm.mm. The following code iterates through every `RLMObject` in every `RLMTable` on a given `RLMRealm` to ensure that each object conforms to `schemaVersion`. (Note: This method currently does not support the renamedProperties method in `RLMMigration` protocol.)
``` objc
//////////////////
// RLMRealm.mm
//////////////////

+ (void)ensureSchemaVersionForDefaultRealm:(NSInteger)schemaVersion withMigration:(id<RLMMigration>)migration
{
    [RLMRealm ensureSchemaVersion:schemaVersion realmPath:defaultRealmFileName withMigration:migration];
}

+ (void)ensureSchemaVersion:(NSInteger)schemaVersion realmPath:(NSString *)realmPath withMigration:(id<RLMMigration>)migration
{
    if (schemaVersion == self.schemaVersion) {
        return;
    }
    else if (schemaVersion < self.schemaVersion) {
        @throw [NSException exceptionWithName:@"realm:invalid_version" 
                                       reason:@"The schemaVersion to ensure is less than the current Realm's schemaVersion"
                                     userInfo:nil];
    }

    // TODO: Implement me to call RLMMigration Protocol methods
}

```
<br>
<a name="migration_protocol"/>
#### RLMMigration Protocol
A delegate class must implement this in order to support migration. The class implementing this protocol is passed into RLMRealm's `ensureSchemaVersion:withMigration:` method.
``` objc
//////////////////
// RLMMigration.h
//////////////////
@protocol RLMMigration <NSObject>

@optional
/**
 Implement this method to perform per-object migrations.

 @param oldObjectValues   	The old version values of an object as an NSDictionary to migrate.
 @param objectClass  		The object class to create.
 @param fromVersion 		The version of the old object to migrate.

 @return            A new migrated object that will be used to update the row.
 */
- (RLMObject *)migrateValues:(NSDictionary *)oldObjectValues objectClass:(Class)objectClass fromVersion:(NSUInteger)fromVersion;

/**
 This method is to allow the developer to add additonal migration logic that is dependent on
 having all objects updated to their latest models. This is where a user could add, delete,
 and link objects through queries.

 @param realm       The realm performing migration
 @param fromVersion The version of the old object to migrate.
*/
- (void)realm:(RLMRealm *)realm willEndMigrationFromVersion:(NSUInteger)fromVersion;

/**
 Implement this method when renaming properties to avoid enumerating all properties.

 @return    A dictionary mapping old property names to new property names.
 */
- (NSDictionary *)renamedProperties;

@end
```
<br>
<a name="implementing_protocol"/>
#### Implementing RLMMigration Protocol
[WIP] Here is a class implementing the `RLMMigration` protocol to support version migrations on `Person` and `Dog`. Version switching is handled at the Model level.
```objc
/////////////////////////
// MyMigrationDelegate.h
/////////////////////////
@interface MyMigrationDelegate : NSObject <RLMMigration>

@end

/////////////////////////
// MyMigrationDelegate.m
/////////////////////////
@implementation MyMigrationDelegate

- (RLMObject *)migrateValues:(NSDictionary *)oldObjectValues objectClass:(Class)objectClass fromVersion:(NSUInteger)fromVersion
{
	RLMObject *object;

	if (objectClass == [Person class]) {
		object = [Person migratedObject:oldObject fromVersion:oldVersion];
	}
	else if (objectClass == [Dog class]) {
		object = [Dog migratedObject:oldObject fromVersion:oldVersion];
	}

	return object;
}

- (void)realm:(RLMRealm *)realm willEndMigrationFromVersion:(NSUInteger)fromVersion
{
	// Perform operations on realm. Operations performed here ensure the schema is the latest version.
}

@end
```
<br>
##### Person
``` objc
//////////////////
// Person.h
//////////////////

@interface Person : RLMObject

@property NSString *fullName;
@property NSDate   *dob;
@property RLMArray<Dog> dogs;

+ (Person *)migratedObject:(RLMObject *)oldObject fromVersion:(NSUInteger)fromVersion;

@end
```

``` objc
//////////////////
// Person.m
//////////////////

@implementation Person

+ (Person *)migratedObject:(RLMObject *)oldObject fromVersion:(NSUInteger)fromVersion
{
	Person *person = [[Person alloc] init];

	if (fromVersion == 1) {
		// Version 1 Model
		// @property NSString *firstName;
		// @property NSString *lastName;
		// @property NSDate   *dob;
		NSString *fullName = [NSString stringWithFormat:@"%@ %@", oldObject[@"firstName"], oldObject[@"lastName"]];
		person.fullName = fullName;
		person.dob = oldObject[@"dob"];
		person.dogs = nil;
	}
	else if (fromVersion == 2) {
		// Version 2 Model
		// @property NSString *firstName;
		// @property NSString *lastName;
		// @property NSDate   *dob;
		// @property RLMArray<Dog> *dogs;

		NSString *fullName = [NSString stringWithFormat:@"%@ %@", oldObject[@"firstName"], oldObject[@"lastName"]];
		person.fullName = fullName;
		person.dob = oldObject[@"dob"];
		person.dogs = oldObject[@"dogs"]; // Not sure if this will even work either since it's an RLMArray<Dog>

		// This should not work if the above doesn't work
		person.dogs[0].name = [NSString stringWithFormat:@"%@-%@", fullName, person.dogs[0].name];
	}

	return person;
}

@end
```
<br>
##### Dog
``` objc
//////////////////
// Dog.h
//////////////////

@interface Dog : RLMObject

@property NSString *name;
@property Person   *human;

+ (Dog *)migratedObject:(RLMObject *)oldObject fromVersion:(NSUInteger)fromVersion;
```

``` objc
//////////////////
// Dog.m
//////////////////

@implementation Dog

+ (Dog *)migratedObject:(RLMObject *)oldObject fromVersion:(NSUInteger)fromVersion
{
	// ...
}

@end
```
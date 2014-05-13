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
	[[RLMRealm defaultRealm] ensureSchemaVersion:3 withMigration:[MyMigrationDelegate new]];

	// Use Case #2: Custom Realm
	// [[RLMRealm realmWithPath:kCustomRealmPath] ensureSchemaVersion:7328];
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
 `RLMRealm` instance will compare `schemaVersion` passed to version in hidden `RLMTable`. If versions do not
 match, then `migration` is called to perform migration.
*/
- (void)ensureSchemaVersion:(NSInteger)schemaVersion withMigration:(id<RLMMigration>)migration;
```
<br>
[WIP] Here is the implementation draft for `ensureSchemaVersion:withMigration:` in RLMRealm.mm. The following code iterates through every `RLMObject` in every `RLMTable` on a given `RLMRealm` to ensure that each object conforms to `schemaVersion`. (Note: This method currently does not support the renamedProperties method in `RLMMigration` protocol.)
``` objc
//////////////////
// RLMRealm.mm
//////////////////

- (void)ensureSchemaVersion:(NSInteger)schemaVersion withMigration:(id<RLMMigration>)migration
{
	if (schemaVersion == self.schemaVersion) {
		return;
	}
	else if (schemaVersion < self.schemaVersion) {
		@throw [NSException exceptionWithName:@"realm:invalid_version" 
									   reason:@"The schemaVersion to ensure is less than the current Realm's schemaVersion"
                                     userInfo:nil];
	}

	if (migration) {
		if ([migration respondsToSelector:@selector(realm:migrateObject:objectClass:fromVersion:)]) {
			for (NSUInteger i = 0; i < self.tableCount; i++) {
				NSString *tableName = [self nameOfTableWithIndex:i];
				RLMTable *table = [self tableWithName:tableName];
		
				for (NSUInteger j = 0; j < table.rowCount; j++) {
					id object = [table rowAtIndex:j]; // Not sure if this will return the old object with old properties.
					RLMObject *migratedObject = [migration migrateObject:object objectClass:[object class] fromVersion:self.schemaVersion];
					[table updateObject:migratedObject atIndex:j];
				}
			}
	
		}

		if ([migration respondsToSelector:@selector(realm:willEndMigrationFromVersion:)]) {
			[migration realm:self willEndMigrationFromVersion:self.schemaVersion];
		}

		self.schemaVersion = schemaVersion;
	}
	else {
		@throw [NSException exceptionWithName:@"realm:undefined_migration" 
									   reason:@"No migration specified for schema version mismatch"
                                     userInfo:nil];
	}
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
 
 @param realm       The realm performing migration
 @param oldObject   The old version of the object to migrate.
 @param oldVersion  The object class to create.
 @param fromVersion The version of the old object to migrate.
 
 @return            A new migrated object that will be used to update the row.
 */
- (RLMObject *)realm:(RLMRealm *)realm migrateObject:(RLMObject *)oldObject objectClass:(Class)objectClass fromVersion:(NSUInteger)oldVersion;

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

- (RLMObject *)realm:(RLMRealm *)realm migrateObject:(RLMObject *)oldObject objectClass:(Class)objectClass fromVersion:(NSUInteger)oldVersion
{

}

- (void)realm:(RLMRealm *)realm willEndMigrationFromVersion:(NSUInteger)fromVersion
{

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

@end
```

``` objc
//////////////////
// Person.m
//////////////////

@implementation Person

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

@end
```

``` objc
//////////////////
// Dog.m
//////////////////

@implementation Dog

@end
```
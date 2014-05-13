The migration process begins at `application:didFinishLaunchingWithOptions:` when `ensureSchemaVersion:` is called
``` objc
//////////////////
// AppDelegate.m
//////////////////

static NSString * const kCustomRealmPath = @"foo.realm"; 

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{	
	// Use Case #1
	[[RLMRealm defaultRealm] ensureSchemaVersion:3];

	// Use Case #2: Custom Realm
	// [[RLMRealm realmWithPath:kCustomRealmPath] ensureSchemaVersion:7328];
}
```
<br>
There will be a new property and method added to RLMRealm in order for Migrations to work as proposed.
``` objc
//////////////////
// RLMRealm.h
//////////////////

/**
 This property gets set from a hidden RLMTable when this object is created or migrated.
*/
@property (nonatomic, assign, readonly) NSUInteger version;

/**
 `RLMRealm` instance will compare `version` passed to version in hidden `RLMTable`. If versions do not
 match, then `migration` is called to perform migration.
*/
- (void)ensureSchemaVersion:(NSInteger)version;
```
<br>
[WIP] Here is the implementation for `ensureSchemaVersion:` in RLMRealm.mm. The following code iterates through every `RLMObject` in every `RLMTable` on a given `RLMRealm` to ensure that each object conforms to `version`. 
When a non-matching version is detected, then we check if the object implements the `RLMMigration` protocol. If the object does, then we perform the migration specified in the protocol.  (Note: This method currently does not support the renamedProperties method in `RLMMigration` protocol.)
``` objc
//////////////////
// RLMRealm.mm
//////////////////

- (void)ensureSchemaVersion:(NSInteger)version
{
	// Psuedo Code for initiating migration through ensuring schema version
	// for each table in realm
		// for each object in table
			// if ([object respondsToSelector:@selector(migrateOldObjectFromVersion:)] && [object respondsToSelector:@selector(version)])
				// while object != version
					// object = [object migrateOldObjectFromVersion:object.version]
			// else
				// throw migration exception. migration protocol not implemented for class.

	for (NSUInteger i = 0; i < self.tableCount; i++) {
		NSString *tableName = [self nameOfTableWithIndex:i];
		RLMTable *table = [self tableWithName:tableName];
		
		for (RLMObject *object in table) {
			if ([object respondsToSelector:@selector(migrateOldObjectFromVersion:)] && [object respondsToSelector:@selector(version)]) {
				while (object.version != version) {
					NSUInteger previousVersion = object.version;
					object = [object migrateOldObjectFromVersion:object.version];
					
					if (object.version == previousVersion) {
						@throw [NSException exceptionWithName:@"realm:migration_version_not_specified" 
										   			   reason:@"Migrated object did not update version")]
                                         			 userInfo:nil];
					}
				}
			}
			else {
				@throw [NSException exceptionWithName:@"realm:undefined_migration" 
										   	   reason:[NSString stringWithFormat:@"Migration protocol not implemented for class %@", NSStringFromClass([object class])]
                                         	 userInfo:nil];
			}
		}
	}
}
```
<br>
Here is the `RLMMigration` protocol that an RLMObject subclass must implement in order to support migration.
``` objc
//////////////////
// RLMMigration.h
//////////////////
@protocol RLMMigration <NSObject>

@optional

@property (nonatomic, assign) version;

/**
 Implement this method to perform per-object migrations. 
 
 @param fromVersion  	The version of the old object to migrate.
 
 @return            	A new migrated object.
 */
- (RLMObject *)migrateOldObjectFromVersion:(NSUInteger)fromVersion;

/**
 Implement this method when renaming properties to avoid enumerating all properties.
 
 @return    A dictionary mapping old property names to new property names.
 */
- (NSDictionary *)renamedProperties;

@end
```
<br>
[WIP] Here is a `Person` class implementing the `RLMMigration` protocol to support 3 version migrations
``` objc
//////////////////
// Person.h
//////////////////

@interface Person : RLMObject <RLMMigration>

// Version 3
@property NSString *fullName;
@property NSDate   *dob;

@end
```

``` objc
//////////////////
// Person.m
//////////////////

@implementation Person

- (RLMObject *)migrateOldObjectFromVersion:(NSUInteger)fromVersion
{
	RLMObject *migratedObject = [[RLMObject alloc] init];

	switch (fromVersion) {
		case 1: {
			// Version 1 Model
			// @property NSString *firstName;
			// @property NSString *lastName;
			// @property NSString *dob;
			NSString * dob = self[@"dob"];

			NSDateFormatter *formatter = [NSDateFormatter new];
			[formatter setDateFormatter:@"MM/dd/yyyy"];
			NSDate *dobDate = [formatter dateFromString:dob];
		
			migratedObject[@"firstName"] = self[@"firstName"];
			migratedObject[@"lastName"] = self[@"lastName"];
			migratedObject[@"dob"] = dobDate;
			migratedObject.version = 2; // Set model to version migrated to so that the next method call will know which condition to execute next
			break;
		}
		case 2: {
			// Version 2 Model
			// @property NSString *firstName;
			// @property NSString *lastName;
			// @property NSDate *dob;
			NSString *fullName = [NSString stringWithFormat: @"%@ %@", oldObject[@"firstName"], oldObject[@"lastName"]];

			migratedObject[@"fullName"] = fullName;
			migratedObject[@"dob"] = self[@"dob"];
			migratedObject.version = 3;
			break;
		}
		case 3: { 
			// This technically won't get called depending on implementation of ensureSchemaVersion:
			// Version 3
			// @property NSString *fullName;
			// @property NSDate   *dob;
			NSLog(@"Do nothing. Object is up-to-date.");
			return self;
		}
		default: {
			@throw [NSException exceptionWithName:@"realm:undefined_migration" 
										   reason:[NSString stringWithFormat:@"No migration specified from version %lu", (unsigned long)fromVersion]
                                         userInfo:nil];
			break;
		}
	}

	return migratedObject;
}

@end
```
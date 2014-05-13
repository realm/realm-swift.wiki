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

Here is the implementation for `ensureSchemaVersion:` in RLMRealm.mm. The following code iterates through every `RLMObject` in every `RLMTable` on a given `RLMRealm` to ensure that each object conforms to `version`. 
When a non-matching version is detected, then we check if the object implements the `RLMMigration` protocol. If the object does, then we perform the migration specified in the protocol.  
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

Here is the `RLMMigration` protocol that an object must implement in order to support migration.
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

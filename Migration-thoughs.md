The current migration interface gets complex if users have multiple stages that depend on each other (essentially they will be forced to continually rewrite the old conversions, which can be difficult and error prone). This is a page to collect thoughts about alternative ways we could implement migrations to mitigate these problems (and hopefully end up with something that will seem easy and intuitive to the user).

Here is an example of a migration done with the current interface:

```obj-c
RLMMigrationBlock migrationBlock = ^NSUInteger(RLMMigration *migration, NSUInteger oldSchemaVersion) {
        [migration enumerateObjects:Person.className block:^(RLMObject *oldObject, RLMObject *newObject) {
            if (oldSchemaVersion < 1) {
                // combine name fields into a single field
                newObject[@"fullName"] = [NSString stringWithFormat:@"%@ %@", oldObject[@"firstName"], oldObject[@"lastName"]];
            }
            if (oldSchemaVersion < 2) {
                // give JP a dog
                if ([newObject[@"fullName"] isEqualToString:@"JP McDonald"]) {
                    Pet *jpsDog = [[Pet alloc] initWithObject:@[@"Jimbo", @(AnimalTypeDog)]];
                    [newObject[@"pets"] addObject:jpsDog];
                }
            }
        }];
        [migration enumerateObjects:Pet.className block:^(RLMObject *oldObject, RLMObject *newObject) {
            if (oldSchemaVersion < 3) {
                // convert type string to type enum
                newObject[@"type"] = @([Pet animalTypeForString:oldObject[@"type"]]);
            }
        }];
        return 3;
    };
```

# Declarative

The key problem in the current interface, is that while we get the `oldObject`, it represents the object as it is in the current state on file. So you can't really be sure that the contents is valid for all migration stages.

An way to get around this could be to declare transformations for each version separately. Then they would each be guaranteed to get the correct in and out versions of the objects, and you would never have to update old versions:

```obj-c
NSDictionary *migration = @{@1: @{
                                @"Person": ^(RLMObject *oldObject, RLMObject *newObject) {
                                    // combine name fields into a single field
                                    newObject[@"fullName"] = [NSString stringWithFormat:@"%@ %@", oldObject[@"firstName"], oldObject[@"lastName"]];
                                }},
                            @2: @{
                                @"Person": ^(RLMObject *oldObject, RLMObject *newObject) {
                                    // give JP a dog
                                    if ([newObject[@"fullName"] isEqualToString:@"JP McDonald"]) {
                                        Pet *jpsDog = [[Pet alloc] initWithObject:@[@"Jimbo", @(AnimalTypeDog)]];
                                        [newObject[@"pets"] addObject:jpsDog];
                                    }
                                }},
                            @3: @{
                                @"Pet": ^(RLMObject *oldObject, RLMObject *newObject) {
                                    // convert type string to type enum
                                    newObject[@"type"] = @([Pet animalTypeForString:oldObject[@"type"]]);
                                }}
                            };

[RLMRealm applyMigrations:migration];
```

One benefit of this would be that you could group transformations for each version together. So if there one version changed several classes, you could group the transformations together.

I am not really happy with the NSDictionary syntax for defining the stages. Maybe we could find a more readable way to attain the same benefits.

# Imperative

The opposite way of the spectrum would be to go fully imperative with the dynamic interface. Instead of doing the schema conversion automatically in the background and just handing the users objects for transformations, we could let them do it all themselves (extrapolating how the dynamic interface could end up looking):

```obj-c
[RLMRealm applyMigrationBlock:^NSUInteger(NSUInteger version, RLMRealm *dynamicRealm) {
    RLMDynamicArray *person = [dynamicRealm getObjects:@"Person"];

    if (version < 1) {
        // combine name fields into a single field
        [persons addPropertyNamed:@"fullName" withType:RLMPropertyTypeString];

        for (RLMObject *person in persons) {
            person[@"fullName"] = [NSString stringWithFormat:@"%@ %@", person[@"firstName"], person[@"lastName"]];
        }

        [persons removePropertyNamed:@"firstName"];
        [persons removePropertyNamed:@"lastName"];
    }
    if (version < 2) {
        // add a pet data type
        RLMDynamicArray *pets = [dynamicRealm createNewTypeNamed:@"Pet"];
        [pets addPropertyNamed:@"name" withType:RLMPropertyTypeString];
        [pets addPropertyNamed:@"type" withType:RLMPropertyTypeString];

        // add links to pets to persons
        [person insertPropertyNamed:@"pets" atPosition:1 withLinksTo:pets];

        // give JP a dog
        RLMObject *jp = [persons findObjectWhere:@"fullName == 'JP McDonald'"];
        if (jp) {
            RLMObject *jimbo = [pets addObject:@[@"Jimbo", @"Dog"]];
            [jp[@"pets"] addObject:jimbo];
        }
    }
    if (version < 3) {
        RLMDynamicArray *pets = [dynamicRealm getObjects:@"Pet"];

        // convert type string to type enum
        [persons addPropertyNamed:@"newType" withType:RLMPropertyTypeInt];
        for (RLMObject *pet in pets) {
            pet[@"newType"] = @([Pet animalTypeForString:pets[@"type"]]);
        }
        [persons removePropertyNamed:@"type"];
        [persons renamePropertyNamed:@"newType" to:@"type"];
    }
}];
```

This would be a lot more code for user to write (and could therefore also be more error prone), but it _would_ give them the power and flexibility to pretty much anything. It would also totally sidestep the issues with renames being hard to detect and similar. But it would obviously demand that we had a really feature complete dynamic interface (not necessarily a bad thing :-)).
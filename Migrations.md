Migrations are necessary because developers may choose to remove or edit the properties available for RLMObjects at different versions of their application. Similarly, they may introduce or remove new RLMObjects. Hence, they may face a situation where the code of the app expects a certain schema, but the file existing on disk was written by a previous version of the app, in a different schema. Migrations are a way to resolve this conflict by updating the file on disk to match the expectations of the current version of the code.

## When to start a migration
We should encourage all developers to add a migration check on application launch. At that time, they should be able to manually specify which version of the schema this particular app is expecting (e.g. `ensureRealmAtVersion(4);`)

## Versioning
- **Versioning should be global**, not per object. You often need to create/update/delete multiple objects inside a single migration (e.g. when you split one class into two). You can’t attach a migration or version to a single realm either, since one RLMObject class may be persisted to multiple Realms. So versioning is done per app.
- **Versioning should be sequential**: you should be able to use any integer as version. By default using 1, 2, 3… may be the easiest, but for large teams, it may be interesting or necessary to use unix epochs instead (so two developers can add migrations to the codebase on different branches without stepping on each other’s toes). FCModel has an [interesting design](https://github.com/marcoarment/FCModel#schema-creation-and-migrations) we should probably emulate, based around a series of distinct if statements:

    ```objc
    if (*schemaVersion < 1) {
        if (! [db executeUpdate: …
        ]) failedAt(1);

        if (! [db executeUpdate:@"CREATE INDEX IF NOT EXISTS name ON Person (name);"]) failedAt(2);

        *schemaVersion = 1;
    }

    // Note each if is distinct, which allows for incremental migrations
    if (*schemaVersion < 2) {
        if (! [db executeUpdate:@"ALTER TABLE Person ADD COLUMN title TEXT NOT NULL DEFAULT ''"]) failedAt(3);
        *schemaVersion = 2;
    }

    // And so on...
    if (*schemaVersion < 3) {
        if (! [db executeUpdate:@"CREATE TABLE..."]) failedAt(4);
        *schemaVersion = 3;
    }
    ```

## Operations Users should be able to perform during a migration
- **Realm Schema**
  - Add a new RLMObject class (can be implicit)
  - Delete an existing RLMObject (should be explicit: it will confirm the data on disk should be deleted)
- **Object Schema**
  - Add property
  - Delete property (will confirm the data for that property should be deleted)
  - Rename property
  - Change property type (probably will need to take a block defining how to convert the values)
- **Object Values**
  - Arbitrary mapping of one value to another. Examples
    
    ```
    object.name = old_object.first_name + ' ' + old_person.last_name;
    object.dog  = Dogs.where("some conditions are matched")[0];
    object.status = "new";
    …
    ```
    
    In the case of assignments from the previous version of the object (e.g. `person.name = old_person.first_name + ' ' + old_person.last_name;`), it is assumed that the old object will be accessed through the dynamic interface; on iOS, Dynamic objects will look & feel as if they came from the Typed interface (thanks to some work Ari is undertaking at the moment to generate RLMObject classes on the fly)

## Order of operations
I should be able to apply any of the transformations in the previous section in some arbitrary order: for example, it’s very common to need to add a property (Object Schema operation), then fill it by copying the value from another object (Object Value operation), then delete the old object (Realm Schema operation)


## Other considerations
- Developers may have multiple realms, that need to be migrated slightly differently. It’s safe to assume that if one RLMObject class exists in multiple realms, it should be migrated at the same time and in the same way on all these realms.
- Building migrations incrementally (e.g. “here’s how to go from v1 to v2. Here’s how go from v2 to v3. etc.”) seems to be the easiest for developers to write and maintain, but as applications grow large, we may want to allow for shortcuts (e.g. “here’s how to go from v1 to v10”) so that we don’t have to run 10 separate migrations in a row)
- It may make sense to allow migrations to be split into multiple files, otherwise the migration function will be extremely long.

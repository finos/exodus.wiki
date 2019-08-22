# Why use JSON in an Oracle database?
* Rapid delivery of schema definition changes.
This is an extremely useful property.  In conventional tabular databases adding or removing a column can be painful; code invalidation, errors in the application layer when unexpected columns are read back, or are found to be missing, are just some of the problems.  There are ways to mitigate this, but they are typically coded for by only exposing the data to its clients through restrictive procedural interfaces.  JSON overcomes this neatly – new attributes can be ignored until they are handled, removed attributes can be handled by testing a `“$.schemaVersion”` attribute (more on that later in this document).

* Flexibility in what is stored in the database without the need for Data Dictionary changes (generally there should be no need for data dictionary changes when simply adding or removing attributes.  Although there are caveats, for example if the attribute being added or removed is a foreign key, or for some other reason needs to be exposed as a first-class column).

* Its portable, JSON documents can be easily parsed and managed by the application layer. 
Furthermore, because Oracle can handle transaction concurrency and read consistency very well, developers and designers are not obliged to make huge, unwieldy JSON documents as they might with other JSON database technologies.  Handling more than one table is NOT problematic in Oracle, especially regarding read consistency and transaction management.  In fact, smaller more manageable JSON is preferable.

* Oracle has been expanding on its JSON handling capabilities with every release since 12.1.0.2.  https://oracle-base.com/articles/12c/json-support-in-oracle-database-12cr2

## Principle considerations when using JSON to represent your data.
* Control of data design becomes even more important.  

* With increased development speed, one must be careful not to subvert good design.  Data design needs to be carefully controlled and not become a “free for all”.
* The temptations for middle-tier/application developers to treat the database as a bucket of bits, or a “data soup” If you will, rather than a carefully designed store is a powerful one.  That urge needs to be contained.  The above points cannot be overstated, because humans are _the_ critical variable when it comes to well-designed systems, it’s certainly almost never the technology.

## Words Of Caution
If this flexibility is overused, then one may end up with lots for code to handle multiple “versions” of a document.  In other words, technical-debt or “Cruft” build up before even the first version of the software is exposed to the userbase.  One approach to consider with JSON documents is to add a root attribute of “schemaVersion” (`$.schemaVersion`).  All JSON documents stored within the database could have this attribute and the application layer can handle the content of the document appropriately in a contextual way.  This contextual flexibility does not mean to encourage a laissez-faire approach to data design because a proliferation of versions can rapidly become unmanageable.  If this “schemaVersion” technique is considered then one should be careful to “process out” the older data versions either through JIT (just-in-time migration), or a batch-controlled migration, in a timely manner.  This is easier to control through controlled migration because JIT migrations might take a indeterminate amount of time to filter through the affected rows.

### Keys
Key values should be well understood at least before starting the initial document design.  Keys of all kinds should be exposed as first class columns (avoid using virtual columns – in other words a table that just contains a payload JSON with all other columns as virtual columns that “extract” values should be avoided), this allows the database to correctly use referential integrity and makes it easier for visual scanning of the data.  Moreover, virtual columns (notably as keys) present difficulties for replication technologies such as Golden Gate.

### Avoid Anti Patterns
Since documents are essentially miniature schemas, data design must be carefully considered against application design (for example it might be “convenient” for the application to create an array of name-value pairs such as 
~~~
[{“attrName”: “some attribute name”, “attrValue”: ”some value”}….]
~~~
But this would be a data-design anti-pattern.  The developer would, in a sense, be using the JSON to handle some other loosely defined data, in other words meta-metadata.  The beauty of JSON is that one can simply add another attribute (it doesn’t need to be an array of name value pairs, because JSON already _is already_ a name value pair store).

### One Source Of Change
The database should be careful not to become a data manipulator, for example through stored procedures.  This is especially true if the application has any form of caching, although there are caveats to this generalisation.

When returning data to the application layer its best if the response is as vanilla as it can be.  In other words, respond with what is stored in the database.  It should be decided very early on in the application design phase that the application layer is the only layer permitted to modify the data.  There are important caveats to this rule.  Large (typically at down time) data fixes or data migrations are best handled in a pure data manipulation language closest to the data.  In other words, SQL and PL/SQL.  Up-time data fixes are possible, but cache invalidation and refresh approaches need to be considered.

[Exodus is FREE! And Can Help You Move To A JSON Datastore](https://github.com/finos/exodus "Exodus Can Help You Migrate To A JSON Datastore")

![alt text](https://github.com/finos/exodus/blob/master/exodus_logo_small.jpg "Exodus")

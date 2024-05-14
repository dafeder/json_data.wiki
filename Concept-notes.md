This module is a proof of concept for an improved metastore for DKAN. To better decouple various systems, and perhaps to explore the capabilities of using JSON as content and directly supporting different types of linked and referenced data and schemas, I'm going to try creating a standalone module for a dedicated JSON data entity.

## Provisional requirements

* JSON Data entities are revision-able but non-fieldable content entities.
* The json_data property uses the JSON Field module to store JSON using native database types.
* Schema discovery uses the ideas laid out in GetDKAN/dkan#3761
* Schemas can contain references to sub-schemas, and validation will properly de-reference them (need to test validation libraries for support)
* On load, an `@id` property is added at the top level. This is ignored on storage.
* Schemas that are just literal values (no object, just "string" or "number at top level) are stored using JSON-LD attributes to ensure still valid JSON (e.g. `{"@value": "my string literal"}`. These will be de-serialized on load by default unless specifically requested.
* The json_data property on the entity form can use the json editor or the json_schema_widget, which should be broken off into its own module.
* References are supported but work differently than in DKAN currently
  * We use the standard JSON reference notation - `{"$ref": "[URI]"}`
  * URIs are stored internally using either alternative schemes (e.g. 'internal:/my_identifier', or maybe just UUIDs?) but expressed as either absolute URLs or paths.
  * When de-referencing, an `@id` property is added to an object. This can be enabled or disabled with parameters. For references to literals (rather than objects) we would use `{"@id": "[URI]", "@value": "My Keyword"}` in place of the string literal.
  * A `@id` property can be included in a nested object in a post when the particular property is to be referenced. If the `@id` maps to an existing entity of the correct schema, it will be updated rather than creating a newly referenced entity.
* JSON properties are accessible on the object via magic getter methods using JSON Path. Maybe also for setting?
* Entire node object includes magic `__toString()`. 

## Usage notes

* Discourage using references for any properties that will be changed often. We should not guarantee that referenced content will be revertible; references should be reserved for more taxonomic properties like `theme` or `publisher`, while `distribution` should be included directly inside the dataset.

## Possible features, questions

* Schemas are also versionable
* Entity has a "slug" field where a unique name can be assigned to the entity, which will be interchangeable with the UUID
* Use core rest API?
* Allow references to other Drupal entities? 
* Should schemas be implemented as bundles? Do they have to be configuration entities or can they be defined in the codebase? (UPDATE: looks like they can, see [here](https://www.drupal.org/docs/create-custom-content-types-with-bundle-classes).)

## DKAN Integration notes

* Perhaps this module should supply a JsonContentEntityBase or something that can be extended by DKAN if any methods need to be added to the class that don't make sense in this module.
* We should avoid any referencing in the downloadURL field or its equivalents. Let's decouple completely and 
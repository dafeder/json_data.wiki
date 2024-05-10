This module is a proof of concept for an improved metastore for DKAN. To better decouple various systems, and perhaps to explore the capabilities of using JSON as content and directly supporting different types of linked and referenced data and schemas, I'm going to try creating a standalone module for a dedicated JSON data entity.

## Provisional requirements

* JSON Data entities are revision-able but non-fieldable content entities.
* The json_data property uses the JSON Field module to store JSON using native database types.
* Schema discovery uses the ideas laid out in GetDKAN/dkan#3761
* Schemas can contain references to sub-schemas, and validation will properly de-reference them
* The json_data property on the entity form can use the json editor or the json_schema_widget, which should be broken off into its own module.
* References are supported but work differently than in DKAN currently
  * We use the standard JSON reference notation - `{"$ref": "[URI]"}`
  * URIs are stored internally using either alternative schemes (e.g. 'internal:/my_identifier', or maybe just UUIDs?) but expressed as either absolute URLs or paths.
  * When de-referencing, an `@id` property is added to an object. This can be enabled or disabled with parameters. For references to literals (rather than objects) we would use `{"@id": "[URI]", "@value": "My Keyword"}` in place of the string literal.

## Possible features

* Schemas are also versionable
* Entity has a "slug" field where a unique name can be assigned to the entity, which will be interchangeable with the UUID



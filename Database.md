# Blueprint 
Blueprints serve as a template for Services. They provide the default settings for services that belong to it, and would be the instance users interact with to manage which fields should exist for their services. Relationship-wise, most things would point to this.

field | example | description
-|-|-
name | Something Cool | Just a human readable name, I guess.

# Service
Services hold the actual settings that are set for a given service.

field | example | description
-|-|-
settings | {"some_key": "some_value"} | a json blob of all settings this service has set.
webhook | http://localhost:8000/refresh_settings | A simple endpoint to nuke the settings cache.
blueprint_id | 1 | This is the foreign key to the Blueprint instance this service uses. Services would use this blueprint to validate its own settings.

# Field
Field should have the information necessary to ensure that we can build a serializer from them

field | example | description
-|-|-
key | field_name | The key in the json we'll eventually be storing for these. This should be unique with its blueprint_id.
default | dynamic stuff | The default value this field would have if unset.
type | string | This value would correspond with a serializer field we'd use to validate the value when set
blueprint_id | 1 | This is the foriegnkey to the Blueprint instance it belongs to.

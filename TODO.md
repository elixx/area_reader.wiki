* mob import and creation

* setting equipment types (use `evennia.contrib.clothing.Clothing` - detect clothing_type)

* store original vnum as an attribute in spawned objects
    * allow future imported areas to connect exits existing rooms based on original vnum

* change the rooms_enumerated, rooms_created, etc. status booleans to be persistent. We could record these statuses, per areaname, in the Evennia DB. This would make it possible to prevent importing of an area that has already been spawned.

    * It would then be possible to keep a directory of .ARE files that get checked for new content and automatically spawned on reload.
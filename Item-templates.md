Item template with default values:

```json
{
"count" : 64,
"type":["NORMAL"],
"materialID" :""
}

```

### Count

Maximum stack size.

### Type

What kind of item it is.
Possible values (ignores capitalization):
* normal
* chestplate
* leggings
* boots
* helmet
* axe
* bow
* crossbow
* pickaxe
* shield
* shovel

Chestplate, boots, helmet, and leggings can show up together, the id will be postfixed with the type.

### Material ID

The id of a tool or armor material to use for this item.
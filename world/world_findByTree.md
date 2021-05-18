## ![](images/shared.png "SHARED") world:findByTree

```lua
entity world:findByTree(table idTree)
```

> Finds an entity in the world and sub-worlds (ships) by using the idTree

📝 To get the **idTree** use \*\*[entity:getParentTreeList()](entity_getParentTreeList)

### Arguments

| Type  | Name   | Description                                                        | Optional |
| ----- | ------ | ------------------------------------------------------------------ | -------: |
| table | idTree | The id tree of an entity (by using **entity:getParentTreeList()**) |          |

### Returns

| Type                  |      Description |
| --------------------- | ---------------: |
| [entity](entity_base) | The found entity |

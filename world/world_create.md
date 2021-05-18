## ![](images/server.png "SERVER") world:create

```lua
entity world:create(string name, [entity parentShip])
```

> Creates and spawns a new entity on the world

‌‌ ‌‌

### Arguments

| Type   | Name       | Description                                                | Optional |
| ------ | ---------- | ---------------------------------------------------------- | -------: |
| string | name       | The entity type to be created                              |          |
| entity | parentShip | The [ship](./) to be parented to, if not set, uses "space" |     true |

‌‌ ‌‌

### Returns

| Type         |              Description |
| ------------ | -----------------------: |
| [Entity](./) | The newly created entity |

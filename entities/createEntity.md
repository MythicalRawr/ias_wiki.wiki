## ![](../images/server.png) [World](./):createEntity

---

```lua
entity World:createEntity(string name, [entity parentShip])
```

Creates and spawns a new entity on the world

‌‌ ‌‌

### Arguments

> | Type   | Name       | Description                                                | Optional |
> | ------ | ---------- | ---------------------------------------------------------- | -------: |
> | string | name       | The newly created entity                                   |
> | entity | parentShip | The [ship](./) to be parented to, if not set, uses "space" |     true |

‌‌ ‌‌

### Returns

> | Type         |              Description |
> | ------------ | -----------------------: |
> | [Entity](./) | The newly created entity |

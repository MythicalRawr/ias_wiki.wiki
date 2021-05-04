## ![](images/client.png "CLIENT") [UIInventorySlot](ui_inventory_slot):setData

---

```lua
void UIInventorySlot:setData([table data])
```

> Sets the inventory slot data (this should not be used by the mod, unless it's intended to showcase a item).

---

## <center>⚠️ For an inventory use `ui_inventory` instead. ⚠️</center>

---

**It expects the following data format:**

```lua
{
	"name" = "<item name> [REQUIRED]",
	"description" = "<item description> [REQUIRED]",
	"icon" = "<item icon path> [REQUIRED]",
	"rarity" = "<item rarity> [REQUIRED]",
	"slot" = "<item slot on the inventory> [REQUIRED]",

	"count" = "<item count> [Required if max is set]",
	"max" = "<item max> [Required if count is set]"
}
```

Item's without a `count` and a `max` are **not stackable**

### Arguments

| Type  | Name | Description                                                | Optional |
| ----- | ---- | ---------------------------------------------------------- | -------: |
| table | data | Item data to display (if none is pass, it's an empty slot) |     true |

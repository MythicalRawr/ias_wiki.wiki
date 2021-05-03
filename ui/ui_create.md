## ![](images/client.png "CLIENT") [UI](ui):create

---

```lua
UIBase UI:create(string uiType, [UIBase parent]=nil)
```

> Creates a new ui base element.
>
> - Allowed types :
>   - [frame](ui_frame)
>   - [button](ui_button)
>   - [progress_bar](ui_progress_bar)
>   - [input](ui_input)
>   - [inventory](ui_inventory)
>   - [inventory_slot](ui_inventory_slot)
>   - [label](ui_label)

### Arguments

| Type                | Name   | Description       | Optional |
| ------------------- | ------ | ----------------- | -------: |
| string              | uiType | UI base type      |          |
| [UIBase](ui_UIBase) | parent | UI parent element |     true |

‌‌ ‌‌

### Returns

| Type                |                                                Description |
| ------------------- | ---------------------------------------------------------: |
| [UIBase](ui_UIBase) | The newly created ui element (of the given `uiType` above) |

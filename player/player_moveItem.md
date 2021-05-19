## ![](images/client.png "CLIENT") [Player](player_base):moveItem

```lua
boolean Player:moveItem(Entity old, Entity new, number oldSlot, number newSlot)
```

> Locally moves an item from an inventory to another inventory and sends a validation request to the server

⚠️ The moving player must be marked as a viewer on server and be within range of both inventories!

⚠️ You might want to use [Entity:moveItem](entity_move_item) instead (SERVER-SIDE ONLY)!

### Returns

| Type    |               Description |
| ------- | ------------------------: |
| boolean | Local move was successful |

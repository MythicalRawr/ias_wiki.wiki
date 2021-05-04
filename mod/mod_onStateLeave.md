## ![](images/client.png "CLIENT")![](images/event.png "EVENT") Mod:onStateLeave

---

```lua
void Mod:onStateLeave(string oldState)
```

> Global event called by the game before the state is changed

## Game states

```
mainmenu
loading
ingame
```

### Arguments

| Type   | Name     | Description        | Optional |
| ------ | -------- | ------------------ | -------: |
| string | oldState | The previous state |          |

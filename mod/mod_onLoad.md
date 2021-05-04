## ![](images/shared.png "SHARED")![](images/event.png "EVENT") Mod:onLoad

---

```lua
void Mod:onLoad()
```

> Global event called **ONCE** by the game to pre-cache resources for loading

Ex:

```lua
function Mod:onLoad()
	resources:loadSound("content/sounds/ball.ogg")
	resources:loadSound("content/sounds/singusasong.ogg")

	resources:loadModel("@/content/models/entities/player.obj")
end
```

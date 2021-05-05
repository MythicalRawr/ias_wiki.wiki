## ![](images/shared.png "SHARED") CONSOLE:register

---

```lua
boolean CONSOLE:register(string command, function callback(string[] args) => {boolean, string}, [string description]="", [ConsoleFlags flags]=0)
```

> Registers a new console command (the command id needs to be unique)

---

### <center>⚠️ The callback must return a **boolean** and a **string** (`true` or `false` if sucessfull, and the `error` / `sucess` message) ⚠️</center>

---

Ex:

```lua
CONSOLE:register("my_command", function(args)
	if #args <= 1 then return false, "Missing arguments" end

	CONSOLE:print("Awesome " .. args[2], CONSOLE_LOG_DEBUG)
	return true, ""
end, "My command description", CONSOLE_CHEATS | CONSOLE_ADMIN) -- Admin only and requires cheats
```

### Arguments

| Type                          | Name        | Description                             | Optional |
| ----------------------------- | ----------- | --------------------------------------- | -------: |
| string                        | command     | The command id                          |          |
| function                      | callback    | Callback method (with arguments string) |          |
| string                        | description | Command description                     |     true |
| [ConsoleFlags](console_flags) | flags       | Command flags                           |     true |

### Returns

| Type    |                            Description |
| ------- | -------------------------------------: |
| boolean | If command was registered successfully |

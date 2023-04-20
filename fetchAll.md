Fetch details on the all the jars for a type

## Example:
```Python
import serverjars

all = serverjars.fetchAll(category='snapshot')
print(all)
```

## Arguments:

| Parameter | Type | Description |
| -- | -- | -- |
| category | string | The category of jars (spigot, bukkit, paper, etc..) |
| max| integer | The maximum amount of results to respond with. (Default: 5)|

## Returns
Returns a list of [Jars](./Jar)
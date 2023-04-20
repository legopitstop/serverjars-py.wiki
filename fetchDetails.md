Fetch the details of a single jar.

Returns a [Jar](./Jar)

## Example:
```Python
import serverjars

details = serverjars.fetchDetails('paper', '1.19.3')
print(details)
```

## Arguments:

| Parameter | Type | Description |
| -- | -- | -- |
| category | string | The category of jars (spigot, bukkit, paper, etc..) |
| version | integer | The version of the jar (don't provide for latest)|

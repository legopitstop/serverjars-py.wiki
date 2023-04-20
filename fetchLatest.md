Fetch details on the latest jar for a type

Returns a [Jar](./Jar)

## Example:
```Python
import serverjars

latest = serverjars.fetchLatest(category='paper')
print(latest)
```

## Arguments:

| Parameter | Type | Description |
| -- | -- | -- |
| category | string | The category of jars (spigot, bukkit, paper, etc..) |

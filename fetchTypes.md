Fetch a list of the possible jar types.

Returns a list of jar types

## Example:
```Python
import serverjars

types = serverjars.fetchTypes()
print(types)

subtypes = serverjars.fetchTypes(type='bedrock')
print(subtypes)
```

## Arguments:

| Parameter | Type | Description |
| -- | -- | -- |
| type | string | The type of jars (bedrock, proxies, servers, etc...). Leave empty to see the list of all types |

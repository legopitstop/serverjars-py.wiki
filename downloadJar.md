Fetch a direct download link to a specific jar type with either the latest version or a specified one.

## Example:
```Python
import serverjars

def on_finish(jar: serverjars.Jar):
    print('Downloaded', jar)

serverjars.downloadJar('snapshot', finishcommand=on_finish)
```

## Arguments:

| Parameter | Type | Description |
| -- | -- | -- |
| category | string | The category of jars (spigot, bukkit, paper, etc..) |
| file | string | The destination file path. |
| version | string| The version of the jar (don't provide for latest) |
| thread| boolean | When true it will download this jar on a separate thread. |
| finishcommand| function | Function to call when the jar has finished downloading. |

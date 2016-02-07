This is a listing of default events in Pyblish.

<br>
<br>
<br>

| Event            | Arguments                            | Description
|:-----------------|:-------------------------------------|:------------
| instanceToggled  | `instance`, `new_value`, `old_value` | An Instance was toggled in the GUI
| pluginToggled    | `instance`, `new_value`, `old_value` | A Plug-in was toggled in the GUI

<br>
<br>
<br>

### Examples

```python
import pyblish.api

def on_instance_toggled(instance, new_value, old_value):
  print("%s was toggled from %s to %s" % (instance, new_value, old_value))

pyblish.api.register_callback("instanceToggled", on_instance_toggled)
```
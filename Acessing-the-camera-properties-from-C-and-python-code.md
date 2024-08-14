# Accessing Properties of `pylonsrc` GStreamer Element

The `pylonsrc` element has a child property named "cam" and "stream" which in turn has a the detailed properties of the camera and the streamgrabber. This document outlines how to get and set these properties in both C/C++ and Python.

As an example the access to the feature `cam::Gain` is documented

## C/C++

### Using GstChildProxy

```c
#include <gst/gst.h>

// Assuming you have a pointer to your pylonsrc element
GstElement *pylonsrc = /* your pylonsrc element */;

// Get the Gain value
gdouble gain_value;
gst_child_proxy_get(GST_CHILD_PROXY(pylonsrc), "cam::Gain", &gain_value, NULL);

// Set the Gain value
gst_child_proxy_set(GST_CHILD_PROXY(pylonsrc), "cam::Gain", 10.3, NULL);
```

### Alternative Method: Direct Child Access

```c
#include <gst/gst.h>

// Assuming you have a pointer to your pylonsrc element
GstElement *pylonsrc = /* your pylonsrc element */;

// Get the child object
GObject *cam_object;
g_object_get(G_OBJECT(pylonsrc), "cam", &cam_object, NULL);

// Get the Gain value
gdouble gain_value;
g_object_get(cam_object, "Gain", &gain_value, NULL);

// Set the Gain value
g_object_set(cam_object, "Gain", 10.3, NULL);

// Don't forget to unref the child object when you're done
g_object_unref(cam_object);
```

## Python

### Using GObject Properties

```python
import gi
gi.require_version('Gst', '1.0')
from gi.repository import Gst

# Initialize GStreamer
Gst.init(None)

# Create the pylonsrc element
pylonsrc = Gst.ElementFactory.make("pylonsrc", "pylon_source")

# Get the child element
cam = pylonsrc.get_child_by_name('cam')

# Get the Gain value
gain_value = cam.get_property('Gain')

# Set the Gain value
cam.set_property('Gain', 10.3)
```

### Using GstChildProxy

```python
import gi
gi.require_version('Gst', '1.0')
from gi.repository import Gst

# Initialize GStreamer
Gst.init(None)

# Create the pylonsrc element
pylonsrc = Gst.ElementFactory.make("pylonsrc", "pylon_source")

# Get the Gain value
gain_value = Gst.ChildProxy.get_property(pylonsrc, 'cam::Gain')

# Set the Gain value
Gst.ChildProxy.set_property(pylonsrc, 'cam::Gain', 10.3)
```

## Error Handling

Always check for errors when accessing properties:

### C/C++

```c
GError *error = NULL;
gdouble gain_value;

if (!gst_child_proxy_get(GST_CHILD_PROXY(pylonsrc), "cam::Gain", &gain_value, NULL)) {
    g_printerr("Failed to get Gain property\n");
    // Handle error
}
```

### Python

```python
try:
    gain_value = cam.get_property('Gain')
except GObject.GError as e:
    print(f"Failed to get Gain property: {e}")
    # Handle error
```

## Efficiency Tips

1. Cache the child object if you need to access it frequently.
2. For repeated access in C/C++, consider caching the property ID.
3. In Python, you can use `find_property()` to get the property's parameter specification for repeated access.


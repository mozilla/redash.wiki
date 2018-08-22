## What Are Extensions?
Extensions are additional features that do not exist in the core Redash implementation but are loaded from a library. In the case of STMO, this library is independently maintained in a <a href="https://github.com/mozilla/redash-stmo">separate repository</a> and <a href="https://pypi.org/project/redash-stmo/">distributed on pypi</a> An extension can have two parts, a front-end consisting of HTML, CSS, and/or Javascript code and a back-end consisting of Python code. These two parts are loaded in different ways.

## How Are Back-end Extensions Loaded?
Backend extensions are created with a mechanism in Python called "<a href="https://packaging.python.org/specifications/entry-points/">entry points</a>". Entry points allow for individual components of a library to be discovered and loaded by other code. In order for a component to be loaded as an extension, first it needs to be registered as an entry point in the extension library's `setup.py` file.

```
setup(
    name='extension_package_name'
    entry_points={
        'entry.point.group.name': [
            'entry_point_name = package_name.file_name:entry_function_name',
            ...
        ]
    }
    ...
)
```

A full example can be found <a href="https://github.com/mozilla/redash-stmo/blob/master/setup.py#L24">here</a>

Once the extensions library is installed in the main repository (e.g. `pip install redash-stmo`), the extensions can then be discovered and loaded as needed like this:

```
from pkg_resources import iter_entry_points

extension_return_values = {}
for entry_point in iter_entry_points('entry.point.group.name'):
    extension = entry_point.load()
    extension_return_values[entry_point.name] = extension()
```

Note:
* `entry.point.group.name` is the same as specified in `setup.py`
* `entry_point.load()` returns the function `entry_function_name` specified in `setup.py`
* `entry_point.name` comes from the `entry_point_name` specified in `setup.py`

A full example can be found <a href="https://github.com/mozilla/redash/blob/master/redash/extensions.py">here</a>.

In Redash, back-end extensions are <a href="https://github.com/mozilla/redash/blob/master/redash/__init__.py#L146">initialized at runtime</a> when a flask app is created.

## How Are Front-end Extensions Loaded?

Frontend extensions are loaded in a similar manner as backend extensions. However, frontend extensions need to be available at build time so that they can be picked up by <a href="https://webpack.js.org/">`webpack`</a>


## How Do I Create a New Extension?

Now that we've covered how front-end and back-end extensions are loaded, creating a new extension is quite easy!
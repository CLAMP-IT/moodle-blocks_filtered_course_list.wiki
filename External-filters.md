Starting with v3.4.0 it is possible for third-party Moodle plugins to define a filter which FCL can use.

# How to include an external filter

The first step is to find and install a plugin that offers an FCL filter. Then, simply go to the settings page of FCL -- the external filter will appear at the top. Check the box to activate it and click save changes. If you uninstall the plugin that provides the filter, it will become unavailable.

The identifier of the external filter will be shown in the settings label in parenthesis. Use this identifier to reference the external filter from the filter config area. To see what parameters the external filter accepts, you will have to consult either the providing plugin's documentation or the external filter file itself.

# How to provide a filter

As a plugin maintainer, providing a filter is relatively simple. Create a file called `fcl_filter.php` somewhere in your plugin (we recommend the plugin root, but that's not required). This file must define a class `[myfiltername]_fcl_filter`. For an example, see `tests/behat/data/external_filter.php` -- this is the sample filter used by the FCL for its internal Behat tests. Let's take a look at some key lines from that file:

> `require_once(get_config('core', 'dirroot') . '/blocks/filtered_course_list/locallib.php');`

This is essential, since you'll be extending a class from FCL. You don't have to use this particular incantation, but `locallib.php` needs to be `require`d.

> `class test_fcl_filter extends \block_filtered_course_list\filter {`

Here we define our class, and extend the base filter class from FCL.

### getshortname()

```
public static function getshortname() {
   return 'test';
}
```

This function should return an identifier for the external filter. This identifier/shortname will be used to reference the filter from the FCL multiline configuration. *This must match the filter name in your class.*

### getfullname()

```
public static function getfullname() {
    return 'Test';
}
```

Here we return the full name of the filter.

### getcomponent()

```
public static function getcomponent() {
    return 'block_filtered_course_list';
}
```

And here we return the component.

### getversionsyncum()

```
public static function getversionsyncnum() {
    return BLOCK_FILTERED_COURSE_LIST_FILTER_VERSION_SYNC_NUMBER;
}
```

`getversionsyncnum` is a bit trickier. In this case, the example file is using FCL's internal constant because it is part of the FCL. When you write an external filter class, your `getversioncyncnum()` will need to look something like this:

```
public static function getversionsyncnum() {
    return '1.0.0';
}
```

This number uses semantic version syntax and is maintained separately from the plugin version. It represents the version of the external filter interface, and is used to ensure compatibility between any given external filter and the installed version of FCL. If an external filter's version sync number does not match the FCL's, that external filter will not be enabled.

You can find the external filter version sync number by looking in `locallib.php` at the definition of the `BLOCK_FILTERED_COURSE_LIST_FILTER_VERSION_SYNC_NUMBER` constant (line 34 at the time of this writing).

### validate_line()

```
public function validate_line($line) {
    $keys = array('expanded', 'label');
    $values = array_map(function($item) {
        return trim($item);
    }, explode('|', $line[1], 2));
    $this->validate_expanded(0, $values);
    if (!array_key_exists(1, $values)) {
        $values[1] = 'Test Filter Default Label';
    }
    return array_combine($keys, $values);
}
```

The `validate_line` method is used to validate a line of FCL config. The `$line` argument will be a string representing that line. Let's break down the code a little.

`$keys = array('expanded', 'label');`

Here we define the parameters that our filter will accept. As described elsewhere in the FCL documentation, every value after the first is considered a parameter. The first value is the filter identifier.

```
$values = array_map(function($item) {
    return trim($item);
}, explode('|', $line[1], 2));
```

Here we break out the line into an array and trim each value.

```
$this->validate_expanded(0, $values);
```

`validate_expanded()` is a method provided by the base filter class. All filters should accept an argument that defines whether that filter will be collapsed or expanded by default when the block renders. If you provide parameters that will require validation logic, you can define your own `validate` method(s). See the definition of `validate_expanded` in `classes/filter.php` for details.

```
if (!array_key_exists(1, $values)) {
    $values[1] = 'Test Filter Default Label';
}
```

We define a default label to use if none is provided.

```
return array_combine($keys, $values);
```

And finally, we return the config as key-value pairs.

### get_rubrics()

Rubrics are the class that bridges the gap between filter and rendered block.

```
public function get_rubrics() {
    $courselist = $this->courselist;

    $this->rubrics[] = new \block_filtered_course_list_rubric($this->line['label'],
                        $courselist, $this->config, $this->line['expanded']);
    return $this->rubrics;
}
```

In the case of the example filter, we do no actual filtering of the course list. We simply take the list provided by FCL (all courses in which the current user is enrolled), make it into a rubric, and return it.

A real filter will most likely perform some operation on `$courselist`, depending on what that filter is supposed to do. Note also that a single filter may return more than one rubric. Each rubric corresponds to a collapsable section of the block. Refer to the definition of the rubric class in `locallib.php` for details on the arguments passed to the rubric constructor.
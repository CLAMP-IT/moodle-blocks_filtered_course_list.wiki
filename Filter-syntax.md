# Filter syntax

At the heart of _Filtered course list_ configuration is a textarea where you can define any number of filters you like. This page describes the syntax you can use inside that textarea. Let's start with some examples of valid filters:

```
category   | collapsed | 0 (top level)    | 0 (all descendants)
category   | exp       | 1                | 2 (generations)
shortname  | exp       | Current courses  | S17
regex      | col       | Upcoming courses | (Su|F)17$
completion | c         | Completed...     | complete
completion | e         | Ongoing          | incomplete
generic    | expanded
```

## General rules

* Add one filter per line.
* Use vertical bars (a.k.a. pipes) `|` to separate the different settings for each filter.
* Whitespace at the beginning or end of a value is ignored; you can use whitespace to align multiple filters into neat columns.
* Lines that do not begin with a known filter type will be ignored; you can take advantage of this to add comments to your filter configuration.
* Since pipes `|` are used as separators you should generally avoid using them within a value. For instance, if you try to set `Academic | Fall 2020` as the title of a shortname filter the plugin will misinterpret the pipe as a separator. 
* As an important exception pipes `|` are permissible within the matching string of a `regex` filter.

## Shared fields

The first two fields of each configuration line are always the same: _filtertype_ and _expansion state_.

### Filter type

Filter types are a closed set, and the type names are case-sensitive. 

### Expansion state

If the value provided for the expansion state begins with the letter `e` then the plugin will interpret that value as _expanded_. In all other cases the plugin will interpret it as _collapsed_. You can take advantage of this to use abbreviations in your configuration such as `exp` and `col`. 

## Filter-specific fields

Any fields beyond the first two shared fields are filter-specific. See the relevant filter pages for details.
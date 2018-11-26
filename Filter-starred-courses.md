# Filter starred courses [v4.0.0+]

A starred courses filter returns the courses that a user has starred. Starring courses is a new feature in Moodle 3.6. This filter gives the users some control over the appearance of their filtered course lists.

## Syntax

In addition to the first two fields that are common to all filter types (see the [Filter syntax](https://github.com/CLAMP-IT/moodle-blocks_filtered_course_list/wiki/Filter-syntax) page), a `starred` filters has one additional field: _title_.

* The _title_ determines the display text for the rubric. 

## Example

A `starred` filter line will correspond to one rubric. Here is a likely example:

```
starred | expanded | My starred courses
```

## Ordering

Courses will be sorted by the general sorting strategy employed in the filter settings. 

## Multiples

As usual, users may see a given course in more than one rubric. A starred course will continue to appear in other applicable rubrics.
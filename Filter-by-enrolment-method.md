# Filter courses by enrolment method [v3.4.1+]

Most of the filters offered here return a subset of the courses a user is enrolled in; not so the `enrolment` filter. Some organizations offer courses with `guest` or `self` enrolment. In that case you might want users to see a list of available courses they are not (yet) enrolled in. The `enrolment` filter will display _all_ the courses that have an active instance of one or more designated enrolment methods. We imagine the primary use cases to be `guest` and `self`, since these are the two that are not available to other filters, but the filter will work with any valid enrolment method.

## Syntax

In addition to the first two fields that are common to all filter types (see the [Filter syntax](https://github.com/CLAMP-IT/moodle-blocks_filtered_course_list/wiki/Filter-syntax) page), `enrolment` filters have two additional fields: _methods_ and _title_.

* _Methods_ is a comma-separated list of enrolment types such as `self` or `guest`. 
* The _title_ determines the display text for the rubric. 


## Examples

Each `enrolment` filter line will correspond to one rubric. Here are some likely examples:

```
enrolment | collapsed | guest | Courses that allow guests
enrolment | collapsed | self | Courses that allow self-enrolment
enrolment | collapsed | guest, self | Available courses
```

## Ordering

When filtering for more than one method, courses will _not_ be sorted by method, but by the general sorting strategy employed in the filter settings. 

## Multiples

As usual, users may see a given course in more than one rubric. Note that the "Other courses" rubric will continue to show only courses the user is actually enrolled in.
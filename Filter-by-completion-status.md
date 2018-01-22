# Filter courses by completion status

Organizations that rely on Moodle's course completion status functionality may want to set up filters to group courses by their status. Completion filters will work only if completion tracking has been enabled at the site level and only on courses where completion tracking is enabled. 

## Syntax

In addition to the first two fields that are common to all filter types (see the [Filter syntax](https://github.com/CLAMP-IT/moodle-blocks_filtered_course_list/wiki/Filter-syntax) page), `completion` filters have two additional fields: _title_ and _status_.

* The _title_ determines the display text for the rubric. 
* A _status_ that begins with the letter `c` will be understood as _complete_. 

## Grouping

Each completion tracking filter line will correspond to one rubric. Chances are good that you will want to use something like one or both of the following:

```
completion | expanded  | Ongoing courses    | incomplete
completion | collapsed | Completed courses  | complete
```

The third element of each line is the display title; the fourth and final element indicates the completion state to filter by. 

## Ordering

Since each filter corresponds to a single rubric, so you can simply put the filters in the order in which you'd like them to appear.

Independent of rubric order, you can also set sorting preferences for the course listings. The default is to sort alphabetically by fullname, but you can also sort by course shortname, idnumber or start date. Alternatively you can choose to honor the sort order reflected on the course administration pages. 

## Disambiguation

Because you have control over the rubric titles you can use them to disambiguate, but you do need to bear in mind that the "Other courses" rubric might easily contain courses with identical names. You can use the _Course name template_ setting to help address that problem. Using tokens like `FULLNAME`, `SHORTNAME`, `IDNUMBER` and `CATEGORY` you can easily add disambiguating information to the course links. If your courses are organized into semesterly categories, for instance, you might choose to structure the course links as `FULLNAME (CATEGORY)`.

## Foregrounding

Because each filter corresponds to one rubric, it is easy to use the expansion state of your filters to influence which rubrics are foregrounded.
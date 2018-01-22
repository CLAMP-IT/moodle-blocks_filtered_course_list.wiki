# Filter courses based on category structure

A common arrangement at an educational institution is to put courses into Moodle categories named by semester (e.g. Fall 2017). Organizing courses this way offers administrative advantages with regard to permissioning, visibility, course life cycles, etc. If your category structure is already close to the way you'd like to group the courses, then you may want to use one or more `category` filters in your _Filtered course list_ block. 

## Syntax

In addition to the first two fields that are common to all filter types (see the [Filter syntax](https://github.com/CLAMP-IT/moodle-blocks_filtered_course_list/wiki/Filter-syntax) page), `category` filters have two additional fields: _category id_ and _depth_.

* Category id
  * The plugin expects an integer that corresponds to the desired category's internal id. (If you are on a category page, you can look at the part of the URL that specifies `categoryid=x` to see what that value is.) 
  * Zero `0` is a special case indicating that you wish to include all categories. 
  * After an integer has been found the plugin will ignore the rest of the field. You can take advantage of this to provide clarifying comments (such as the category name).
* Depth
  * The plugin expects an integer indicating the depth at which to descend into child categories. If you choose a depth of `1` then the plugin will find courses only in the immediate category. If you choose `2` the plugin will find courses in the immediate category, but it will also make rubrics for any relevant child categories, etc. 
  * Zero `0` is a special case indicating that you wish to include all descendants. 
  * If you have set the category id to zero `0` then a depth of `1` would include all and only your top-level categories.

**Important:** For the purposes of this filter a course is considered only to be _in_ its immediate parent.

## Grouping

The simplest way to organize the _Filtered course list_ block by category is to add a line like the following to the main _Filter configuration_ field:

```
category | collapsed | 0 | 0
```

This line tells the block to display a collapsed rubric for each category on the site. The first `0` indicates that we want to include all categories, and the second `0` indicates that we want to descend through the whole hierarchy. If we have nested categories, they will be included, though it is important to note that the block does not attempt to indicate the category hierarchy graphically. To help us remember what our configuration means the next time we look at it we can add some notes for our own reference:

```
category | collapsed | 0 (= top level) | 0 (= all decendants)
```

So let's say that our site has the following categories:
* Fall 2016
* Spring 2017
* Fall 2017
* Spring 2018
* Fall 2018

Let's further imagine that a user is logged into the site who is enrolled in courses for Fall 2017 and spring 2018. That user will see a block schematically like the following:

```
  > Fall 2017
  > Spring 2018
```

By clicking on either of the collapsed rubrics the user will reveal the courses in that category in which she is enrolled. 

Simple enough, but of course real sites are often more complicated than that. So let's imagine now that we have a category structure like the following:
* Academic
  * Fall 2016
  * Spring 2017
  * Fall 2017
  * Spring 2018
  * Fall 2018
* Administrative
  * Committees
  * Training
    * Faculty
    * Staff
    * Students
  * Spring 2018

And let's imagine that our user from above is also enrolled in a student training course and a Spring 2018 administrative course. Her filtered course list will now schematically look like this:

```
  > Fall 2017
  > Spring 2018
  > Students
  > Spring 2018
```

A listing like this is likely to cause confusion. There is no indication to the user what the hierarchy is so the overall structure is lost. We can alleviate the problems in various ways. For the moment let's be more specific with our filter. To do so we need to know the internal id for the _Academic_ category. Let's say we learn that the _Academic_ category has the id `2`:

```
category | collapsed | 2 (= Academic) | 0 (= all decendants)
```

Remember that anything between the integer `2` and the next vertical bar `|` is just a note to myself. I put the category name in there just to make my configuration clearer to myself. As long as we have not opted to "Hide other courses" our user will see a block like this:

```
  > Fall 2017
  > Spring 2018
  > Other courses
```

The first two rubrics are the academic semesters below the category we specified while the administrative courses will all show up under "Other courses." 

## Ordering

The category rubrics in the _Filtered course list_ block will follow the order you set in your Course management admin interface, and changing the order there is probably the best way to influence the order within the block. Alternatively you can create create multiple highly specific filters to order the categories independently from the admin order. For instance, if the _Academic > Fall 2017_ category has id `3` and _Academic > Spring 2018_ has id `4`, you could configure your filters as below:

```
category | collapsed | 4 (= Academic > Spring 2018) | 0 (= all decendants)
category | collapsed | 3 (= Academic > Fall 2017)   | 0 (= all decendants)
```

The above configuration will force the order in the block without regard for the order under _Course management_:

```
  > Spring 2018
  > Fall 2017
  > Other courses
```

You can use the _Primary sort_ and _Secondary sort_ settings to influence the order of course listings within a rubric. The default is to sort alphabetically by the course full name, but there are a couple other options as well.

## Disambiguation

Let's go back to the problem of having two categories with identical display names. Another way to solve the problem of the confusing list would be to specify a custom _Category rubric template_. The default is just to show the category `NAME`, but you might decide to show `PARENT — NAME`. Now our display will look like this:

```
  > Academic — Fall 2017
  > Academic — Spring 2018
  > Training — Students
  > Administrative — Spring 2018
```

Or for a slightly different result we could set the _Category rubric template_ to `ANCESTRY` and set the _Category separator_ to ` — `. Now our block will appear as below:

```
  > Academic — Fall 2017
  > Academic — Spring 2018
  > Administrative — Training — Students
  > Administrative — Spring 2018
```

`ANCESTRY` shows the complete lineage for each category.

Setting a _Course name template_ to include `SHORTNAME` or `IDNUMBER` can also help to disambiguate one course listing from another. This may be especially useful if your "Other courses" rubric is likely to contain several items.

Yet another possibility would be to create more than one block. Dedicate one block to the Acadmic categories. After you create it you can go into the block's individual configuration settings to give it a suitable title and to configure it accordingly. Then you can dedicate the other block to the Administrative categories.

## Foregrounding

With regard to expansion state, the value specified in a category configuration line will apply to all rubrics generated by that line. Creating multiple, more specific filters can help to address that issue. Let's assume the following category arrangement (with `categoryid`s in parentheses):
* Academic (`2`)
  * Spring 2018 (`7`)
  * Fall 2018 (`8`)
  * Past courses (`3`)
    * Fall 2017 (`6`)
    * Spring 2017 (`5`)
    * Fall 2016 (`4`)

Now let's configure our filters as below:

```
category | expanded  | 2 (= Academic) | 2 (= two generations)
category | collapsed | 3 (= Academic > Past courses)   | 0 (= all decendants)
```

A user who had enrollments in each semester would see a block laid out this way:

```
  v Spring 2018
      ...
      ...
  v Fall 2018
      ...
      ...
  > Fall 2017
  > Spring 2017
  > Fall 2016
```

It's important that in the first configuration line we are not asking the filter to include all descendants of the _Academic_ category. If we had then we would see all five of the categories expanded, and then we would still see the three collapsed categories. 

It's also worth noting that the idea here is that you create the categories you want to feature at the top of the _Academic_ category, and that you then move them into the _Past courses_ sub-category when you no longer wish to feature them.

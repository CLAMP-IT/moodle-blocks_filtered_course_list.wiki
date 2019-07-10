# Filter courses based on shortnames or idnumbers

Many organizations use semantically structured shortnames or idnumbers for their courses. Rather than assigning a random string of characters you might for instance use something like `HIST-101-3_S18` according to the following pattern: `<department>-<course>-<section>_<semester>`. You can leverage this structure for your _Filtered course list_ blocks by using `shortname`, `regex` or `idnumber` filters. Filtering by shortname or idnumber is much more flexible than filtering by category, but it may also require periodic curation. 

## Syntax

In addition to the first two fields that are common to all filter types (see the [Filter syntax](https://github.com/CLAMP-IT/moodle-blocks_filtered_course_list/wiki/Filter-syntax) page), `shortname`, `regex` and `idnumber` filters each have two additional fields.

* A `shortname` filter has fields for _title_ and _match string_.
  * The _title_ determines the display text for the rubric. 
  * The _match string_ provides a string against which to match course shortnames
* A `regex` filter has fields for _title_ and _regex string_.
  * The _title_ determines the display text for the rubric. 
  * The _regex string_ provides a regex against which to match course shortnames. Exceptionally, pipes `|` are permitted, but backtics will be ignored.
* An `idnumber` filter has fields for _title_ and _match string_.
  * The _title_ determines the display text for the rubric. 
  * The _match string_ provides a string against which to match course idnumbers

## Grouping

A simple `shortname` filter might look like the following:

```
shortname | expanded | Current courses | S18
```

The third element of this filter string sets the display text for the filter rubric, and the last element supplies the string by which to match shortnames. A user enrolled in any courses that match the shortname would see a block with the following schema:

```
  v Current courses
      ...
      ...
  > Other courses
```

Here are some nitty-gritty details to bear in mind: 
* `shortname` and `idnumber` matching are insensitive to case. Our filter will match both `S18` and `s18`.
* `shortname` and `idnumber` filters can match any part of the string. Our `S18` filter will match `CS18_F10` as well as `HIST-101-1_S18`

Obviously you will need to know your shortname or idnumber conventions pretty well in order to use the corresponding filters with confidence. At the same time, we can easily make an improvement over our first attempt by using a filter like the following:

```
shortname | expanded | Current courses | _S18
```

By adding a little more context to the match string we lower the risk of an unintended match. 
To increase our confidence further we could turn to a `regex` filter. Note that `regex` filters apply to course shortnames, not to idnumbers. The term _regex_ is an abbreviation of _regular expressions_ and regex patterns can handle some very sophisticated matching conditions. If you haven't worked with regular expressions before you may find them rather daunting, but even a little regex can go a long way. For instance, just by changing our previous `shortame` filter to a `regex` filter we create a stronger match:

```
regex | expanded | Current courses | _S18
```

The above `regex` filter is narrower than the corresponding `shortname` filter because it is case sensitive; it will not match '_s18'. 

**Watch out!!** Switching a filter from `shortname` to `regex` might have unexpected consequences. In particular there are twelve characters that have a special meaning in a regex: 

> the backslash `\`, the caret `^`, the dollar sign `$`, the period or dot `.`, the vertical bar or pipe symbol `|`, the question mark `?`, the asterisk or star `*`, the plus sign `+`, the opening parenthesis `(`, the closing parenthesis `)`, the opening square bracket `[`, and the opening curly brace `{`

If you need to match one of these characters, you should preceed it with a backslash `\`. See the [Regular Expressions Quick Start](https://www.regular-expressions.info/quickstart.html) for more details. Note also that in our particular context backtics \` will be ignored.

It would be impossible to cover regex comprehensively here, but a little can go a long way. The caret `^`, for instance represents the start of a string while the dollar sign `$` represents the end of a string. Let's modify our filter so that it matches '_S18' only at the end of the shortname:

```
regex | expanded | Current courses | _S18$
```

Or to take it in a different direction, we could create a rubric for all History courses with a filter like the one below:

```
regex | expanded | History courses | ^HIST-
```

Of course, depending on how we are handling cross-listings we might be missing a course with a shortname such as 'CHEM-150/HIST-150-1_S'. We can broaden the match to include 'HIST-' either at the start of the shortname or immediately after a slash `/`:

```
regex | expanded | History courses | (^|/)HIST-
```

Of course a simple `shortname` filter on 'HIST-' may suffice. This is where you need to understand your shortname conventions. Let's consider just a few more examples to see how flexible `regex` filters can be.

To filter the 100-level courses on our hypothetical site:

```
regex | expanded | 100-level courses | -1\d\d-
```

Each of those `\d`s will match any digit, so anything from '-100-' to '-199-' will match. 

Or maybe you want to group courses by academic year:

```
regex | collapsed | 2016—2017 | _(F16|S17)$
```

Here we'll pick up any shortnames that end in '_F16' or '_S17'. 

## Ordering

Ordering rubrics is quite simple for `shortname`, `regex` and `idnumber` filters. Each filter corresponds to a single rubric, so you can simply put the filters in the order in which you'd like them to appear. 

Independent of rubric order, you can also set sorting preferences for the course listings. The default is to sort alphabetically by fullname, but there are other options.

## Disambiguation

Because you have control over the rubric titles you can use them to disambiguate, but you do need to bear in mind that the "Other courses" rubric might easily contain courses with identical names. You can use the _Course name template_ setting to help address that problem. Using tokens like `FULLNAME`, `SHORTNAME`, `IDNUMBER` and `CATEGORY` you can easily add disambiguating information to the course links. If your courses are organized into semesterly categories, for instance, you might choose to structure the course links as `FULLNAME (CATEGORY)`. 

## Foregrounding

Because each filter corresponds to one rubric, it is easy to use the expansion state of your filters to influence which rubrics are foregrounded. 

## A practical, real-life example

We've seen that shortname and idnumber filters are quite flexible, but perhaps it is helpful to close with a practical, real-life example of the filter configuration on a production Moodle.

```
regex | exp | Spring 2018 | 2018S$ 
regex | exp | Winter 2018 | 2018J$
regex | col | Fall 2017   | 2017F$
regex | col | Summer 2017 | 2017A$
regex | col | Spring 2017 | 2017S$ 
```

We use regex expressions to match the year and semester code at the end of each shortname. We list the filters in reverse chronological order and expand whichever ones might be considered current. We label the groups with the semester names rather than with relative terms such as 'current.' For one thing, different users may be thinking of different semesters as current; for another, it's more transparent; finally, it requires less curation. We let the "Other courses" rubric catch older courses and we use `FULLNAME (SEMESTER)` as our course name template to disambiguate identical course titles.
\#\#\# This is a wip draft \#\#\#

A style guide makes PRs easier to review and boosts the quality of feedback. Also, it contributes a consistent naming scheme that keeps the code-base organized.

n64 decomps use a primitive form of Hungarian Notation. See the sm64 style doc. This page extends that doc. It does not replace it.
Try to avoid abbreviations except for those that are very common.

## Common Abbreviations
* Texture palette --> tlut
* Lookup table    --> LUT
* Displaylist      --> dl

### .text variables

Global variables begin with g --> `gMyVariable`
Static variables begin with s --> `sMyVariable`(static means the variable is only used in the one file that it was defined)

## Segmented Data

Segmented data uses snake_case.

### Course Data

Variables begin with `course_` then course_name, the name of the data, and then the data type.

`course_mario_raceway_tree_texture`

### Common Data

`common_finishline_texture`

Course data uses the following convention:
`course_mario_raceway_tree_model`

Every variable begins with `course_` then course_name, the name of the data, and then the data type.

### Common Course Data
`common_finishline_texture`


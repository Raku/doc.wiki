### As of 2018-07-08, there is a new grouping and sorting method for the pod 6 files in directory doc/Language

Note this phase is the first step toward a more general sorting process. It has been implemented, although the pages and groups sort values have not yet been finalized.

The follow-on proposal for phase 2 is [on another page](https://github.com/perl6/doc/wiki/Phase-2:-Document-handling).

### Each file must adhere to these rules or it will not be rendered (or possibly rendered improperly):

+ the file name must end in “.pod6”
+ the file contents must be contained within a “=begin pod/=end pod” delmited block
+ the file must contain one line each of a “=TITLE” and “=SUBTITLE” abbreviated block
+ the “=begin pod” line must have “:page-order<sort-id>” key/value entry for the line’s %config hash; that key’s
  value must follow the convention described below

The “:page-order” value must adhere to the following convention:

+ use a three-character ASCII string consisting of, in order:

  1. a letter [A..Z|a..z]
  2. a digit [0..9]
  3. a digit [0..9]

+ a duplicate sort id within the set of “*.pod6” files will generate an exception during the doc build

+ the value [\w00] is to be used for files with grouping category data

+ child pages of a group, one for example with sort value of ‘B00’, will use a value between ‘B01’ and ‘B99’ so they will be listed under group ‘B00’ in value order

The contents of a group page will look something like this

    =begin pod :page-order<A00>
    =TITLE A
    =SUBTITLE MIGRATING TO P6
    =end pod





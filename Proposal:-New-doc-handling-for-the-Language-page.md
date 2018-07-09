As of 2018-07-08, there is a new grouping and sorting method for the pod 6 files in directory doc/Language:

Each file must adhere to these rules or it will not be rendered (or possibly rendered improperly):

+ the file name must end in “.pod6”
+ the file contents must be contained within a “=begin pod/=end pod” block
+ the file must contain one each of a “=TITLE” and “=SUBTITLE” 
+ the “=begin pod” line must have “:page-order<sort-id>” key/value entry for the line’s %config hash; that key’s
  value must follow the convention described below

The “:page-order” value must adhere to the following convention:


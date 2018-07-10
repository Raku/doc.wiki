### Phase 2 involves more automation to ease the maintenance burden

(**NOTE:** @AlexDaniel suggests making a new document: a pod 6 table, with the appropriate info including page links, which will be given to htmlify. [That may be a future improvement])

The general idea is to have the actual source pod files be in another directory. They would be under version control. (I think it wouldn’t be a bad idea to add another extension on those source files, so we would get something like “tables.pod6.source”.) 

The source files would adhere to the rules as listed in Phase 1 with one exception: the “:page-order” key/value entry would NOT be required, because that will be created by the program described later transforms the source files to their final “.pod6” version in the Language directory.

In that same directory would be a control file (00-POD6-CONTROL) that would have, on each line, a list of each pod file’s =TITLE content as well as the base file name of that pod file (without the .pod6 extension or any extension following it). The file would be the source of the sort order desired when transforming the source files to the final file in the Language directory. It would also be the source of the group names. That file would be under version control, and it should be easy to edit to change the order around at a moment’s notice.

Here is an example of how 00-POD6-CONTROL’s format might look:

    group: The name of the group  # this is the source for an auto-generated pod6 pahe
    the desired title (extracted from file’s TITLE block) stripped-filename
    ... another TITLE...
    group: another group name # ditto: auto-generated group page from this info
    ...

The title entry’s purpose is to help the user manually sort the control file as desired. The title
entry should mirror that in the source file, but the source file has the definitive TITLE.
A warning could be generated and the management file could update it if necessary.

Somewhere in the doc repo directory would be a Perl 6 pod management program which would be used to:

+ create the control file if it doesn’t exist
+ from information in the control file for the Language directory, create the .pod6 files
 (including auto-generated .pod6 files for each group title)

The doc repo Makefile should be modified to detect file changes in the source directory and rebuild the files in the Language directory before htmlify.p6 uses them.

htmlify.p6 will have to be modified to find the newly generated files.

This is an example directory layout under the Language directory:

    Language/.               <== pod6 source dir stays as is
      00-POD6-CONTROL        <== sorting and grouping info comes from this file
      0-html-source/         <== target dir for generated files used by htmlify.p6
      arrays.pod6            <== pod6 source files, authors edit these as needed
      hashes.pod6
      ...more pod6 files...




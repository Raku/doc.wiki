### Problems with the current setup:

+ fragile
+ tight coupling between presentation rendering and source data
+ no live test for checking major changes

### First step, reorg suggestion:

Do not change hidden directories.

Directories to be removed or moved:

    bin/.      # remove
        p6doc  # move to another repo
    assets/    # move to resources/
    highlghts/ # move to resources/
    template/  # move to resources/

Directories remaining:

    doc/             # all source pod6 documents for publication
    resources/       # all source docs needed by the build tools
    util/            # all build tools (add suffix to indicate type: shell, Perl 6, etc.)
    build/           # non-versioned,transient directory of build products
    html/            # non-versioned, transient directory of html products for publishing
    writing-docs/    # information for contributors
    lib/
    xt/
    t/

...
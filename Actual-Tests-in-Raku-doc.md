# Test files SUMMARY

## t/00-meta.t
    only tests meta.
## t/01-load.t
    only has use-ok  Pod::To::BigPage
## t/02-pod-valid.t
    tests pod files returned by Test-Files. It would seem all pod in whole repo
    validation by running `perl6 --doc` on file.
## t/02-tests-valid.t
    tests whether all files with .t pass `perl6 --c`, which test pod6 and syntax.
    test of POD6 duplicated on .t files ?
## t/03-pod6.t
    complains if any file in repo has extension .pod
## t/04-typegraph.t
    tests very specific aspects of 'type-graph.txt'
## t/05-pod-convenience.t
    Tests for Pod::Convenience
## t/06-pod-htmlify.t
    Tests for Pod::Htmlify (not htmlify.p6)
## t/07-tabs.t
    Tests all files for \t , except for LICENSE, Makefile, customtheme, jquery,png,svg,ico
## xt/aspell.t
    Spell check all the pod and most markdown files in the documentation directory.

    Ignore case, and provide a repo-specific list of approved words,
    which include technical jargon, method and class names, etc.

    If the test fails, you can make it pass again by changing the
    text (fixing the spelling issue), or adding the new word to
    C<xt/words.pws> (if it's a word, a class/method name, known
    program name, etc.), or to C<xt/code.pws> (if it's a fragment of
    text that is part of a code example)
## xt/braces.t
    Enforce B<curly braces> and B<square> or B<angle> B<brackets>.
## xt/code.pws
    file used in aspell.t
## xt/double-dots.t
    Avoid using C<..> - usually a typo for C<.> or C<...>
## xt/duplicates.t
    Check for duplicate words in documentation; ignore case.

    Save the last word of each line, comparing it to the next line as well.

    Allow a few well known duplicates, like 'long long'

## xt/examples-compilation.t
    Test all of the code samples in the document files. Wrap snippets
    in enough boilerplate that we are just compiling and not executing
    wherever possible. Allow some magic for method declarations to
    avoid requiring a body.

    Skip any bits marked :skip-test unless the environment variable
    P6_DOC_TEST_FUDGE is set to a true value.

    Note: This test generates a lot of noisy output to stderr; we
    do hide $*ERR, but some of these are emitted from parts of
    the compiler that only know about the low level handle, not the
    Perl 6 level one.

    Note: Because of our use of EVAL, avoid concurrency.
## xt/headings.t
    Checks for capitalisation, but ONLY for =TITLE and =SUBTITLE.
    It omits all =HEAD lines.
## xt/links-not-links.t
    Looks at all pod in Language/ Type/ (not Program/)
    counts lines (not instances) of 'https?:' , but removes some acceptable uses
    Embeds all such lines in pod and compiles them
    Checks if number of links after pod evaluation = hrefs in html.
## xt/perl-nbsp.t
    Perl + nbsp
    all md + pod in repo
## xt/return-type.t
    any reference to returns after multi method sub
    Language/Type space
## xt/space-after-comma.t
    Ensure any text that isn't a code example has a space after each comma.

    documents in repo but not / 'README.' .. '.md' /
## xt/trailing-whitespace.t
    Make sure that no line includes trailing whitespace.

    all files in repo except those listed for \t
## xt/type-graph.t
    checks type-graph.t again, but more generic test of types
## xt/word-variants.t
    tests for 12 words with variants
## xt/words.pws
    file used in aspell.t

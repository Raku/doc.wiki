The Perl 6 `docs` repository is mainly devoted to documentation, but it also includes a good measure of tools, which are mainly used for two purposes
* Convert the documentation to HTML that can be served in the [website](https://docs.perl6.org)
* The `p6doc` command, which is used to search and convert documents to a format that can be viewed in the terminal.

The documentation-generation part is done via a series of perl 6 scripts and modules.
* [`htmlify.p6`](https://github.com/perl6/doc/blob/master/htmlify.p6) which is the script that eventually generates the webpages, and which uses a series of modules under the [`lib`](https://github.com/perl6/doc/tree/master/lib) directory. 
* [`manage-page-order.p6`](https://github.com/perl6/doc/blob/master/util/manage-page-order.p6), which generates an intermediate set of documents that allows us to create a meaningful [landing page for documentation](https://docs.perl6.org/language.html).
* [`POD::To::BigPage`](https://github.com/perl6/perl6-pod-to-bigpage) exports a script that is used to generate [this page](https://docs.perl6.org/perl6.html)
* [`Pod::To::HTML`](https://github.com/perl6/Pod-To-HTML) generates the actual pages in the Perl 6 documentation website.

## What we are going to do in this [Squashathon](https://github.com/rakudo/rakudo/wiki/Monthly-Bug-Squash-Day)

We can work on the documentation, for starters. [There are 199 issues](https://github.com/perl6/doc/issues), many of them for a long time. So working on that is OK, and helpful, during, after, and before the Squashathon.

However, if you feel like getting your hands dirty with Perl 6 code, the main focus should be on issues [with the `build` label](https://github.com/perl6/doc/labels/build), which are related to how the website is generated and tests passed;  issues with [`site`](https://github.com/perl6/doc/labels/site) label do have a big overlap with them, although they also include more HTML specific things.

Downloading and trying to follow the instructions to build the site would be a good way to start. From there on, you can create your own new issues on toolings, or work on existing issues in `perl6/doc`, [`Pod::To::HTML`](https://github.com/perl6/Pod-To-HTML/issues) or [`Pod::To::BigPage`](https://github.com/perl6/perl6-pod-to-bigpage/issues). As usual, help will be available on the [`#perl6` IRC channel](https://perl6.org/IRC)
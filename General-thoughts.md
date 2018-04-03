> As a developer, you may think that your job is to write code.
> I disagree. A developer’s job is to solve a problem through software, and coding
> is just one aspect of software development. Good design and communication
> are just as important, if not more so. --
> Scott Wlaschin, _"Domain Modeling Made Functional"_

## Linear code vs branching code

In linear code means code structured in such a way that it can be separated into a number of simple steps. This makes linear code a winning case with regard to code coverage, because each step can now be covered by a separate unit tests and for `n` steps n tests will be sufficient for complete coverage as opposed to 2^n with monolithic branching constructs.

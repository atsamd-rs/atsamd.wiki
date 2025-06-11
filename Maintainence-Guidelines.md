This page documents some principles of the atsamd-rs maintainers, it contains some guidelines but is not a guide.  Maintaining an open-source project is both a technical and social pursuit, with plenty room for subjectivity and personality.

For contributors, this page is meant to share how we handle maintenance of the atsamd-rs project.  For maintainers, this page is meant to help guide choices that need to be made during maintenance, and provide a level of consistency across the project.

This project is entirely voluntary; although some of us are professionals who use the project for commercial purposes, we are not obligated to work on this project nor to do that work in any particular way.

## Clear Communication
Clear communication is important both in discussion threads, and in the documentation and examples we provide, so that contributors and users can understand how to interact with our project.  A technically great API isn't of much use if it's hard to discover or to understand.

## Quality
The atsamd-rs project is used in a wide variety of contexts from curious hobbyists tinkering with embedded programming for the first time, to experienced developers developing mass-manufactured products.  We aim for a quality of code and documentation that supports all these usages.  This might mean supporting a smaller amount of functionality, but that support being more robust, vs more but less robust functionality.

## Collaboration
To help avoid individual "blind spots" and keep the project generally on track, we usually don't have a person both author a change and review/merge it.  This is a guideline, not a rule, and a degree of pragmatism is appropriate; small and obvious fixes might be reasonable for an experienced maintainer to make unilaterally, and decisions with larger scope might want unanimous agreement from all maintainers.

## Priorities
Bugs in existing functionality usually take precedence over addition of new functionality.  Context-switching should also be taken in to account though, for example if a feature adding PR is nearly complete, and merging it won't interfere with work on another bug, it might make sense to finish the PR before starting on the bug.

## Consistency
Development on a functionality within the project is often driven by just one or two contributors, but a user of the project will use many functionalities across the project.  So, when adding functionality, it should aim for consistency with the rest of the project.
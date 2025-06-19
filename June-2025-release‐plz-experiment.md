We have a few uncertainties about the behaviour of release-plz in our project, I'm running a little experiment to understand this better.

## Questions:
1. Is there a difference between referencing a GH issue in the commit message summary vs body?
2. Should the [conventional commit](https://www.conventionalcommits.org/en/v1.0.0/#summary) scope field match the crate name?

## Setup:
Two issues were opened, to be referenced from a [PR of 5 commits](https://github.com/atsamd-rs/atsamd/pull/875).  Commit messages in the PR were modified as follows:
```
commit feea8a4150a7a581605587bf42b4bebedf4352bc
Author: Justin Beaurivage <code@beaurivage.io>
Date:   Tue May 13 13:20:17 2025 -0400

    deps(hal)!: Update defmt, rng-core, embedded-sdmmc
    
    PR https://github.com/atsamd-rs/atsamd/pull/875

commit f2c64fd97c8ae16e6c7690f2a50b131cb3342122
Author: Justin Beaurivage <code@beaurivage.io>
Date:   Mon May 12 18:03:08 2025 -0400

    chore(ci): Use `cargo fmt` r/t `rustfmt` in CI
    
    PR https://github.com/atsamd-rs/atsamd/pull/875

commit 24dc0cb76f6ee4808d0c8435ded49eb2d99c557e
Author: Justin Beaurivage <code@beaurivage.io>
Date:   Mon May 12 16:47:14 2025 -0400

    removed(spi)!: Remove `spi_future` module (#894)
    
    PR https://github.com/atsamd-rs/atsamd/pull/875

commit 8ec5982374207803e7fe45e038ab64b054b323af
Author: Justin Beaurivage <code@beaurivage.io>
Date:   Mon May 12 15:57:16 2025 -0400

    remove(sercom)!: Remove deprecated SERCOM items
    
    PR https://github.com/atsamd-rs/atsamd/pull/875
    
    Deprecated items related to older SERCOM DMA implementations.
    
    Testing release process: Resolves (#895)

commit deb918e4e81c2aa414bfb652ca869476a5f40921
Author: Justin Beaurivage <code@beaurivage.io>
Date:   Mon May 12 16:29:30 2025 -0400

    chore(atsamd-hal)!: MSRV to 1.85.1, 2024 edition
    
    PR https://github.com/atsamd-rs/atsamd/pull/875
```

The commit messages were edited, and the merge to atsamd-rs/master was done, locally by ianrrees.

Question 1 is addressed by 24dc0cb76f6ee4808d0c8435ded49eb2d99c557e including an [issue](https://github.com/atsamd-rs/atsamd/issues/894) in the commit message summary line, and 8ec5982374207803e7fe45e038ab64b054b323af including a [different issue](https://github.com/atsamd-rs/atsamd/issues/895) in the commit message body.

Question 2 is addressed by deb918e4e81c2aa414bfb652ca869476a5f40921 referencing `atsamd-hal` (the HAL crate name) and feea8a4150a7a581605587bf42b4bebedf4352bc referencing `hal` (saves 7 characters!).

## Observations
1. Issues #894 and #895 similarly show they were referenced in commits.
2. The release-plz [generated PR](https://github.com/atsamd-rs/atsamd/pull/896) has a patch version bump for the HAL and no entry in its changelog.
3. In the GH view of the master branch commits, the issue referenced in the commit message summary line is rendered as a link.  References in the commit message body are also links:

![image](https://github.com/user-attachments/assets/25aa0a4a-b073-4ee6-951a-e91e628d87fb)

4. The original PR had to be manually closed; presumably that is just due to the master branch being updated from ianrrees' computer (using the regular Git CLI) rather than through the GitHub UI.  Might be worth trying the GitHub CLI in future experiments.

## Conclusions
1. Whether to reference an issue from the commit message summary line is a stylistic choice.
2. The experiment was inconclusive on the question of release-plz handling of the scope field.
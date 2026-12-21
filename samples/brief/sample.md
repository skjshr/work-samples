# Do relative links in a GitHub README follow the branch?

*One Question Research Brief · Independent sample · Sources checked 21 December 2026*

**Yes.** If you want readers to see setup instructions for the branch they are browsing, use a relative link. In a root-level `README.md`, write `[Setup](docs/setup.md)`. On GitHub, someone viewing `main` will open the copy on `main`. Someone viewing `release` will open the copy on `release`.

## Why it works

[GitHub’s README guide](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes#relative-links-and-image-paths-in-markdown-files) explains that GitHub resolves relative links from the current file on the branch being viewed. If you move the README into `.github/`, change the link to `../docs/setup.md` to reach the same folder.

**When to use a different link.** If both branches must point to one exact revision, open the target file on GitHub, press `y`, and copy the resulting URL. [GitHub’s permalink guide](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files) explains how the commit ID fixes the version.

## Check it in a test repository

1. Add the same README link on `main` and `release`. In each branch’s `docs/setup.md`, put a different heading, such as “Setup A” and “Setup B”.
2. Open the rendered README on `main` and follow **Setup**. Expect “Setup A”.
3. Switch to `release`, reopen the README, and follow **Setup**. Expect “Setup B”.

**Limit.** The target must exist at that path on each branch. This example covers GitHub’s repository viewer. A published documentation site may resolve links differently. The expected results above come from the documentation and have not been tested in a live repository.

# General process
To contribute to the project, all stages must be completed:
- creating a pull request (PR);
- passing CI;
- review and testing;
- approve and merged into the `main` branch.

# Creating a pull request
## Code style:
Сoming soon ...
## Formatting commits
### General
The generally accepted __50/72 rule__ is used to format commits. 
The __50__ is the maximum number of characters of the commit title, and __72__ is the maximum character length of the commit body.
Commits must have meaning. The pull request should not contain intermediate changes like `Krn: Refactoring` or `Apps/irc: Fix code style`.
### Naming
The commit title must always start with a prefix like `Prefix:`. The prefix means the OS component to which the changes are made.
* `Krn:` - kernel;
* `Drv:` - drivers;
* `Libs:` - libraries;
* `Skins` - skins;
* `Build:` - build system;
* `CI/CD:` - CI/CD;
* `Docs:` - internal  documentation;
* `All:` - for massive changes (try to avoid);
* `Other:` - unclassifiable changes.

If changes are made to a specific OS component, then you need to write the name of the component (by directory name) separated by `/`. For example `Apps/shell:`, `Libs/libimg:`. Text after commit prefix must start with a capital letter.
### Signoff
This is not a mandatory requirement, but signing commits is highly recommended:
```sh
git commit -s -m ...`
```
### Example
```
Apps/shell: Fix getting OS version

Fixed OS version display, as `SF18.13` now returns version information
in a different format.

Signed-off-by: Max Logaev <maxlogaev@proton.me>
```

## Formatting pull request
A pull request must match one pattern:
```
## Issue
...

## Description
...

## Testing
...
```
And solve one or more issues (if they are related).

# Passing CI
CI uses [GitHub Action](https://github.com/kolibrios-nextgen/kolibrios-nextgen/actions), so it starts automatically as soon as you create a PR.

CI checks the formatting of the kernel code and launches a full build of the OS distribution.

# Review and testing
The main developers from KolibriOS-NG Team will study the changes and do some testing according to what you write in the __"Testing"__ section. 
During the review process, either an approval will be received, or there will be a request for additional changes, in rare cases, rejection of the changes.

# Merging into `main`
Committing to the `main` branch is completely prohibited. All changes must go through the stages described above. The PR merging now occurs according to the __Rebase and merge__ principle, so a merge commit is not created and all changes from the PR go into the `master` "as is".

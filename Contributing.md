# General process
To contribute to the project, all stages must be completed:
- creating a pull request;
- passing CI;
- review;
- testing;
- approval from 2-3 developers;
- merged into the `main` branch.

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
* `Docs:` - internal  documentation.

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



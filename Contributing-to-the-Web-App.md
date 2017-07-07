## Conventions
The app follows the [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guide, which is the one that Python officially endorse. `pylint` itself checks for compliance with `PEP 8`, so running `pylint` over your code can check for any style differences. If you use Sublime as your text editor, [`SublimeLinter`](http://sublimelinter.readthedocs.io/en/latest/) is a neat plugin that highlights any style issues in your code. Then, you can install the [PEP 8 plugin](https://github.com/SublimeLinter/SublimeLinter-pep8) for `SublimeLinter`. 

Avoid tracking data files--add them to `.gitignore`.
The reason for this policy is to avoid very noisy diffs, which can occur even if the change is minor. (For instance, updating a single entry in a very long one-line JSON dump.)


## Creating a Release and Versioning
When the code is ready to be released to stakeholders, navigate to [the releases page](https://github.com/BerkeleyAutomation/malasakit-v1/releases) and use the "Draft a new release" button.
The major release number should always be `v1`. (`v2` is explicitly reserved for versions of Malasakit that include an audio interface, such support for feature phones.)
Check with the maintainers on the minor release number.
Releases that add minor fixes to an existing release should use an incrementing patch number (for instance, `v1.25.1`, `v1.25.2`, etc. for patches to `v1.25`).
Releases that are stable but require additional testing should have `-beta` appended to the tag.

When a release is created, it will create `.zip` and `.tar.gz` files with the code on `master` at the time the release was created.
This creates an archive of past versions of Malasakit.

Econ-ARK aims to provide development releases biweekly, if changes have been made in the preceding two weeks.  We aim to make [final (non-development)](https://www.python.org/dev/peps/pep-0440/#final-releases) releases every 3-6 months, depending on demand for new features and our availability to thoroughly test the new stable/default release for bugs and breaking changes.

Our releases are [hosted on PyPI](https://pypi.org/project/econ-ark/).

#### Version Numbering

Econ-ARK uses a variation on [semantic versioning](https://semver.org) to number our releases.  Our releases take the form of _Major.Minor_ for regular releases and _Major.Minor.Patch.Dev_ for development releases. The 0 in the "Major" position indicates that the project as a whole is in its early stages and thus we have a higher likelihood of pushing both intentional and unintentional breaking changes.  Please reach out to us if you are having trouble using our releases or are confused by our processes.  (Also, please note that our oldest releases do not match this naming schema.)

A typical release order for us looks like:

* 0.4.0
* 0.4.0.dev1
* 0.4.0.dev2
* 0.4.0.dev3
* 0.5 <--- contains the changes found in 0.4.0.dev1, 0.4.0.dev2, 0.4.0.dev3

The .dev nomenclature prevents these releases from being installed by default on PyPI.  So a typical user will install 0.4.0 even while 0.4.0.dev1 etc are available - once we release 0.5, that will become the release installed by default.

#### Release Notes

All version releases, however small, will include release notes.  Release notes will be grouped by major features, minor features, and other changes, and will specify any known/potential breaking changes.

In order for a pull request to be merged, it should include a summary line to go in the release notes.  People should indicate if whether the pull request should be categorized as 'major features', 'minor features' or 'other changes'.  If the pull request introduces known breaking changes, it should also include a description of how to adapt your code to fix the breaking change, illustrated with an example.

All pull requests, immediately after merging, should be given the label "add to release notes".  When a new release occurs, the summaries from the pull requests will be incorporated into the release notes and the label will be removed.

#### Odds and Ends 

* In addition to being uploaded to PyPI, all releases after 0.9.1 are available through [HARK's github releases page](https://github.com/econ-ark/HARK/releases/) and are tagged with their release name, for example `0.10.0.dev1`.

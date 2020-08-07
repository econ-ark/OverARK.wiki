### Release History

* Latest stable release: [0.10.3](https://pypi.org/project/econ-ark/0.10.3/) - December 12th, 2019
* Latest development release: [0.10.1.dev5](https://pypi.org/project/econ-ark/0.10.1.dev5/) - September 25th, 2019

See full release history / version history [on PyPI](https://pypi.org/project/econ-ark/) and [on Conda](https://anaconda.org/econ-ark/econ-ark).  You can also check out [the changelog](https://github.com/econ-ark/HARK/blob/master/CHANGELOG.md) for details.

### Steps for creating a new release

- [x] Check if DemARK build is failing: https://github.com/econ-ark/DemARK
- [x] Check that all PRs that should have "ready for next release" label do, ping authors for release notes as needed.
- [x] Collect release notes (see below), when finalized add to CHANGES.md.
- [x] Bump version number in setup.py and in `setup.cfg` and `__init__.py`.
- [x] Submit & merge PR to HARK master branch containing release notes & other above changes.
- [x] Package with `python setup.py sdist`
- [x] Push to test-PyPI: `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
- [x] [Test](https://packaging.python.org/guides/using-testpypi/#using-testpypi-with-pip) the version from test-PyPI: `pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple econ-ark` (will need different command to test a dev release)
- [x] If above works, push to regular PyPI: `twine upload dist/*`
- [x] Tag release on Github and create new release here: [on releases page](https://github.com/econ-ark/HARK/releases/).
- [x] Create branch from tagged version, delete previous release branches if needed.
- [x] Remove "ready for next release" labels.
- [ ] Update this wiki page to point to new releases.

_Follow up: releasing on Conda (from [this guide](https://github.com/econ-ark/HARK/blob/a85ff0ab3a8c122f930488c74b926d4807338868/Documentation/packaging.md))_

(Warning: in following instructions online, I had trouble getting commands to be found, which leads me to believe there's some sort of environment I'm supposed to be activating.  For instance, the docs said to run `conda install anaconda-client` but this didn't work for me, I had to install via `pip install anaconda-client` to get it to recognize `anaconda` as a command.  Then `conda-build` wasn't recognized but `conda build` seemed to work instead.)

- [x] install [conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) and [conda-build](https://conda.io/projects/conda-build/en/latest/install-conda-build.html) and the client, if you haven't already 
- [x] to build the package `conda skeleton pypi econ-ark` then `conda build econ-ark` (note: build is not created within the HARK repository but in a folder where anaconda is installed, the output of `conda build econ-ark` should show you where).  to do this with a dev version, use the syntax `conda skeleton pypi econ-ark --version=0.10.1.dev1` (`conda build econ-ark` should stay the same)
- [x] test this local version with `conda install --use-local econ-ark` (you may have issues with this if your current version of econ-ark was installed into conda via pip rather than `conda install`, which it probably was given our readme instructions)
- [x] log in to the econ-ark anaconda.org account with `anaconda login` ([details](https://conda.io/projects/conda-build/en/latest/user-guide/tutorials/build-pkgs-skeleton.html#optional-uploading-packages-to-anaconda-org))
- [x] upload: `anaconda upload /path-to-reository/HARK/conda-bld/linux-64/econ-ark-version-number.0-py37_0.tar.bz2` (check path + package name, you __will__ need to customize them!)
- [x] make builds for other platforms: `conda convert --platform all $pathtopackage -o outputdir/` and then upload them all, can do them individually or use this script `for directory in *; do anaconda upload $directory/econ-ark-0.10.1.dev5-py37h39e3cac_0.tar.bz2; done` (don't forget to change the version number in the package name)

_Methods to test a release works:_

- install new package and run unit tests
- install new package and run: `>>> import HARK.simulation >>> HARK.simulation.drawBernoulli(5)`
- change import in a remark and see if results change or errors are introduced

### Release Notes for release in progress

NOTE: For next release, put a note, "This is the first release where Python 2 is no longer supported."

### 0.10.3

Release Date: 12-12-2019

#### Major Changes

- Added constrained perfect foresight model solution. ([#299](https://github.com/econ-ark/HARK/pull/299)

#### Minor Changes

- Fixed matplotlib GUI error. ([#444](https://github.com/econ-ark/HARK/pull/444))
- Pinned sphinx dependency. ([#436](https://github.com/econ-ark/HARK/pull/436))
- Fixed bug in ConsPortfolioModel in which the same risky rate of return would be drawn over and over. ([#433](https://github.com/econ-ark/HARK/pull/433))
- Fixed sphinx dependency errors. ([#411](https://github.com/econ-ark/HARK/pull/411))
- Refactored simultation.py. ([#408](https://github.com/econ-ark/HARK/pull/408))
- AgentType.simulate() now throws informative errors if
attributes required for simulation do not exist, or initializeSim() has
never been called. ([#320](https://github.com/econ-ark/HARK/pull/320))


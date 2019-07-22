### Release History

* Latest stable release: [0.10.1](https://pypi.org/project/econ-ark/0.10.1/) - May 30th, 2019
* Latest development release: [0.10.0.dev3](https://pypi.org/project/econ-ark/0.10.0.dev3/) - May 18th, 2019 (same content as 0.10.1)

See full release history / version history [on PyPI](https://pypi.org/project/econ-ark/) and [on Conda](https://anaconda.org/econ-ark/econ-ark).  You can also check out [the changelog](https://github.com/econ-ark/HARK/blob/master/CHANGES.md) for details.

### Steps for creating a new release

- [ ] Check that all PRs that should have "ready for next release" label do, ping authors for release notes as needed.
- [ ] Collect release notes (see below), when finalized add to CHANGES.md.
- [ ] Bump version number in readme, setup.py and in `__init__.py` (`__version__`).
- [ ] Submit & merge PR to HARK master branch containing release notes & other above changes.
- [ ] Package with `python setup.py sdist`
- [ ] Push to test-PyPI: `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
- [ ] [Test](https://packaging.python.org/guides/using-testpypi/#using-testpypi-with-pip) the version from test-PyPI: `pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple econ-ark` (will need different command to test a dev release)
- [ ] If above works, push to regular PyPI: `twine upload dist/*`
- [ ] Tag release on Github and create new release here: [on releases page](https://github.com/econ-ark/HARK/releases/).
- [ ] Create branch from tagged version, delete previous release branches if needed.
- [ ] Remove "ready for next release" labels.

_Follow up: releasing on Conda (from [this guide](https://github.com/econ-ark/HARK/blob/a85ff0ab3a8c122f930488c74b926d4807338868/Documentation/packaging.md))_

(Warning: in following instructions online, I had trouble getting commands to be found, which leads me to believe there's some sort of environment I'm supposed to be activating.  For instance, the docs said to run `conda install anaconda-client` but this didn't work for me, I had to install via `pip install anaconda-client` to get it to recognize `anaconda` as a command.  Then `conda-build` wasn't recognized but `conda build` seemed to work instead.)

- [ ] install [conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) and [conda-build](https://conda.io/projects/conda-build/en/latest/install-conda-build.html) and the client, if you haven't already 
- [ ] to build the package `conda skeleton pypi econ-ark` then `conda build econ-ark` (note: build is not created within the HARK repository but in a folder where anaconda is installed, the output of `conda build econ-ark` should show you where).  to do this with a dev version, use the syntax `conda skeleton pypi econ-ark --version=0.10.1.dev1` (`conda build econ-ark` should stay the same)
- [ ] test this local version with `conda install --use-local econ-ark` (you may have issues with this if your current version of econ-ark was installed into conda via pip rather than `conda install`, which it probably was given our readme instructions)
- [ ] log in to the econ-ark anaconda.org account with `anaconda login` ([details](https://conda.io/projects/conda-build/en/latest/user-guide/tutorials/build-pkgs-skeleton.html#optional-uploading-packages-to-anaconda-org))
- [ ] upload: `anaconda upload /path-to-reository/HARK/conda-bld/linux-64/econ-ark-version-number.0-py37_0.tar.bz2` (check path + package name, you __will__ need to customize them!)
- [ ] make builds for other platforms: `conda convert --platform all $pathtopackage -o outputdir/` and then upload them all (afaik you need to do them individually withn `anaconda upload`)

_Methods to test a release works:_

- install new package and run unit tests
- install new package and run: `>>> import HARK.simulation >>> HARK.simulation.drawBernoulli(5)`
- change import in a remark and see if results change or errors are introduced

### Release Notes for release in progress (0.10.1.dev1)

### 0.10.0.dev1

Release Date: 07-20-2019

#### Breaking Changes
- See #302 under minor changes.

#### Major Changes
- Adds BayerLuetticke notebooks and functionality. ([#328](https://github.com/econ-ark/HARK/pull/328))

#### Minor Changes
- Fixes one-asset HANK models for endowment economy (had MP wired in as the shock). ([#355](https://github.com/econ-ark/HARK/pull/355))
- Removes jupytext *.py files. ([#354](https://github.com/econ-ark/HARK/pull/354))
- Reorganizes documentation and configures it to work with Read the Docs. ([#353](https://github.com/econ-ark/HARK/pull/353))
- Adds notebook illustrating dimensionality reduction in Bayer and Luetticke. ([#345](https://github.com/econ-ark/HARK/pull/345))
- Adds notebook illustrating how the Bayer & Luetticke invoke the discrete cosine transformation(DCT) and fixed copula to reduce dimensions of the problem.([#344](https://github.com/econ-ark/HARK/pull/344))
- Makes BayerLuetticke HANK tools importable as a module. ([#342](https://github.com/econ-ark/HARK/pull/342))
- Restores functionality of SGU_solver. ([#341](https://github.com/econ-ark/HARK/pull/341))
- Fixes datafile packaging issue. ([#332](https://github.com/econ-ark/HARK/pull/332))
- Deletes .py file from Bayer-Luetticke folder. ([#329](https://github.com/econ-ark/HARK/pull/329))
- Add an empty method for preSolve called checkRestrictions that can be overwritten in classes inheriting from AgentType to check for illegal parameter values. ([#324](https://github.com/econ-ark/HARK/pull/324))
- Adds a call to updateIncomeProcess() in preSolve() to avoid solutions being based on wrong income process specifications if some parameters change between two solve() calls. ([#323](https://github.com/econ-ark/HARK/pull/323))
- Makes checkConditions() less verbose when the checks are not actually performed by converting a print statement to an inline comment. ([#321](https://github.com/econ-ark/HARK/pull/321))
- Raises more readable exception when simultate() is called without solving first. ([#315](https://github.com/econ-ark/HARK/pull/315)) 
- Removes testing folder (part of ongoing test restructuring). ([#304](https://github.com/econ-ark/HARK/pull/304))
- Fixes unintended behavior in default simDeath(). Previously, all agents would die off in the first period, but they were meant to always survive. ([#302](https://github.com/econ-ark/HARK/pull/302)) __Warning__: Potentially breaking change.


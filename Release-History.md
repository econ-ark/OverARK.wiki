### Release History

* Latest stable release: [0.10.1](https://pypi.org/project/econ-ark/0.10.1/) - May 30th, 2019
* Latest development release: [0.10.0.dev3](https://pypi.org/project/econ-ark/0.10.0.dev3/) - May 18th, 2019 (same content as 0.10.1)

See full release history [on PyPI](https://pypi.org/project/econ-ark/) and [on Conda](https://anaconda.org/econ-ark/econ-ark).

### Steps for creating a new release

- [x] Check that all PRs that should have "ready for next release" label do, ping authors for release notes as needed.
- [x] Collect release notes (see below), when finalized add to CHANGES.md.
- [x] Bump version number in readme, setup.py and in `__init__.py` (`__version__`).
- [x] Submit & merge PR to HARK master branch containing release notes & other above changes.
- [x] Package with `python setup.py sdist`
- [x] Push to test-PyPI: `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
- [x] [Test](https://packaging.python.org/guides/using-testpypi/#using-testpypi-with-pip) the version from test-PyPI: `pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple econ-ark` (will need different command to test a dev release)
- [x] If above works, push to regular PyPI: `twine upload dist/*`
- [x] Tag release on Github and create new release here: [on releases page](https://github.com/econ-ark/HARK/releases/).
- [x] Create branch from tagged version, delete previous release branches if needed.
- [x] Remove "ready for next release" labels.

_Follow up: releasing on Conda (from [this guide](https://github.com/econ-ark/HARK/blob/a85ff0ab3a8c122f930488c74b926d4807338868/Documentation/packaging.md))_

(Warning: in following instructions online, I had trouble getting commands to be found, which leads me to believe there's some sort of environment I'm supposed to be activating.  For instance, the docs said to run `conda install anaconda-client` but this didn't work for me, I had to install via `pip install anaconda-client` to get it to recognize `anaconda` as a command.  Then `conda-build` wasn't recognized but `conda build` seemed to work instead.)

- [ ] install [conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) and [conda-build](https://conda.io/projects/conda-build/en/latest/install-conda-build.html) and the client, if you haven't already 
- [ ] to build the package `conda skeleton pypi econ-ark` then `conda build econ-ark` (note: build is not created within the HARK repository but in a folder where anaconda is installed, the output of `conda build econ-ark` should show you where)
- [ ] test this local version with `conda install --use-local econ-ark` (you may have issues with this if your current version of econ-ark was installed into conda via pip rather than `conda install`, which it probably was given our readme instructions)
- [ ] log in to the econ-ark anaconda.org account with `anaconda login` ([details](https://conda.io/projects/conda-build/en/latest/user-guide/tutorials/build-pkgs-skeleton.html#optional-uploading-packages-to-anaconda-org))
- [ ] upload: `anaconda upload /path-to-reository/HARK/conda-bld/linux-64/click-7.0-py37_0.tar.bz2` (check path + package name!)

_Methods to test a release works:_

- install new package and run unit tests
- install new package and run: `>>> import HARK.simulation >>> HARK.simulation.drawBernoulli(5)`
- change import in a remark and see if results change or errors are introduced

### Release Notes for release in progress (0.10.0.dev3)

### 0.10.0.dev3

Release Date: 05-17-2019

#### Major Changes
- Fixes multithreading problems by using Parallels(backend='multiprocessing'). ([287](https://github.com/econ-ark/HARK/pull/287))
- Fixes bug caused by misapplication of check_conditions. ([284](https://github.com/econ-ark/HARK/pull/284))
- Adds functions to calculate quadrature nodes and weights for numerically evaluating expectations in the presence of (log-)normally distributed random variables. ([258](https://github.com/econ-ark/HARK/pull/258))

#### Minor Changes
- Adds method decorator which validates that arguments passed in are not empty. ([282](https://github.com/econ-ark/HARK/pull/282)
- Lints a variety of files.  These PRs include some additional/related minor changes, like replacing an `exec` function, removing some lambdas, adding some files to .gitignore, etc. ([274](https://github.com/econ-ark/HARK/pull/274), [276](https://github.com/econ-ark/HARK/pull/276), [277](https://github.com/econ-ark/HARK/pull/277), [278](https://github.com/econ-ark/HARK/pull/278), [281](https://github.com/econ-ark/HARK/pull/281))
- Adds vim swp files to gitignore. ([269](https://github.com/econ-ark/HARK/pull/269))
- Adds version dunder in init. ([265](https://github.com/econ-ark/HARK/pull/265))
- Adds flake8 to requirements.txt and config. ([261](https://github.com/econ-ark/HARK/pull/261))
- Adds some unit tests for IndShockConsumerType. ([256](https://github.com/econ-ark/HARK/pull/256))

#### Other Notes


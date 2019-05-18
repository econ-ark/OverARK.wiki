### Release History

* Latest stable release: [0.9.1](https://pypi.org/project/econ-ark/0.9.1/) - July 19th, 2018
* Latest development release: [0.10.0.dev2](https://pypi.org/project/econ-ark/0.10.0.dev2/) - April 18th, 2019

See full release history [on PyPI](https://pypi.org/project/econ-ark/0.9.0/).

### Steps for creating a new release

- [x] Check that all PRs that should have "ready for next release" label do, ping authors for release notes as needed.
- [ ] Collect release notes (see below), when finalized add to CHANGES.md.
- [ ] Bump version number in readme, setup.py and in `__init__.py` (`__version__`).
- [ ] Submit PR to HARK master branch containing release notes & changes to setup.py.
- [ ] Package with `python setup.py sdist`
- [ ] Push to test PyPI & test: `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
- [ ] If above works, push to regular PyPI: `twine upload dist/*`
- [ ] Tag release on Github and create new release here: [on releases page](https://github.com/econ-ark/HARK/releases/).
- [ ] Create branch from tagged version, delete previous release branches if needed.
- [ ] Remove "ready for next release" labels.

Methods to test a release works:
- install new package and run unit tests
- install new package and run: `>>> import HARK.simulation >>> HARK.simulation.drawBernoulli(5)`
- change import in a remark and see if results change or errors are introduced

### Release Notes for release in progress (0.10.0.dev2)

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


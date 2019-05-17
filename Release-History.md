### Release History

* Latest stable release: [0.9.1](https://pypi.org/project/econ-ark/0.9.1/) - July 19th, 2018
* Latest development release: [0.10.0.dev2](https://pypi.org/project/econ-ark/0.10.0.dev2/) - April 18th, 2019

See full release history [on PyPI](https://pypi.org/project/econ-ark/0.9.0/).

### Steps for creating a new release

- [x] Check that all PRs that should have "ready for next release" label do, ping authors for release notes as needed.
- [x] Collect release notes (see below), when finalized add to CHANGES.md.
- [x] Bump version number in setup.py and in __version__ 
- [x] Submit PR to HARK master branch containing release notes & changes to setup.py.
- [x] Package with `python setup.py sdist`
- [x] Push to test PyPI & test: `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
- [x] If above works, push to regular PyPI: `twine upload dist/*`
- [x] Tag release on Github and create new release here: [on releases page](https://github.com/econ-ark/HARK/releases/).
- [x] Create branch from tagged version, delete previous release branches if needed.
- [x] Remove "ready for next release" labels.

Methods to test a release works:
- install new package and run unit tests
- install new package and run: `>>> import HARK.simulation >>> HARK.simulation.drawBernoulli(5)`
- change import in a remark and see if results change or errors are introduced

### Release Notes for release in progress (0.10.0.dev2)

### 0.10.0.dev2

Release Date: 04-18-2019

#### Major Changes

#### Minor Changes
- Fix verbosity check in ConsIndShockModel ([250](https://github.com/econ-ark/HARK/pull/250))

#### Other Notes


### Release History

Latest stable release: [0.9.1](https://pypi.org/project/econ-ark/0.9.1/) - July 19th, 2018

Latest development release: [0.10.0.dev1](https://pypi.org/project/econ-ark/0.10.0.dev1/) - April 12th, 2019

### Steps for creating a new release

- [ ] Check that all PRs that should have "ready for next release" label do, ping authors for release notes as needed.
- [ ] Collect release notes (see below), when finalized add to CHANGES.md.
- [ ] Bump version number in setup.py.
- [ ] Submit PR to HARK master branch containing release notes & changes to setup.py.
- [ ] Package with `python setup.py sdist`
- [ ] Push to test PyPI & test: `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
- [ ] If above works, push to regular PyPI: `twine upload dist/*`
- [ ] Tag release on Github and create new release here: [on releases page](https://github.com/econ-ark/HARK/releases/).
- [ ] Remove "ready for next release" labels.

### Release Notes for release in progress (0.10.0.dev2)

### 0.10.0.dev2

Release Date: 04-??-2019

#### Major Changes

#### Minor Changes

#### Other Notes


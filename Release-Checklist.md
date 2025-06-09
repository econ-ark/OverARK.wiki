### Release History

* Latest release: [0.16.0](https://pypi.org/project/econ-ark/0.16.0/)

See full release history / version history [on PyPI](https://pypi.org/project/econ-ark/) and [on Conda](https://anaconda.org/conda-forge/econ-ark). 

You can also check out [the changelog](https://github.com/econ-ark/HARK/blob/master/Documentation/CHANGELOG.md) for details.

### Steps for creating a new release

- [x] Consider: Check if DemARK build is failing: https://github.com/econ-ark/DemARK
- [x] Follow the SciPy ecosystem policy on NumPy and Python dependencies, [NEP 29](https://numpy.org/neps/nep-0029-deprecation_policy.html) (loosely)
- [x] Check that all PRs that should have "ready for next release" label do, ping authors for release notes as needed.
- [x] Collect release notes (see below), when finalized add to CHANGELOG.md.
- [x] Bump version number in `pyproject.toml` and `__init__.py`.
- [x] Submit & merge PR to HARK master branch containing release notes & other above changes.
- [x] Package with `python -m build`. This will create a `dist/` directory with source distribution files in it.
- [x] Get an API token from test-PyPI (only shown once), and copy-paste it in a special way on Windows
- [x] Push to test-PyPI: `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
- [x] [Test](https://packaging.python.org/guides/using-testpypi/#using-testpypi-with-pip) the version from test-PyPI: `pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple econ-ark` (will need different command to test a dev release)
- [x] Or.... try running `pip install dist/econ-ark-0.10.8.tar.gz` or the equivalent for the new release
- [x] If above works, push to regular PyPI: `twine upload dist/*`
- [x] Tag release on Github and create new release here: [on releases page](https://github.com/econ-ark/HARK/releases/).
- [x] Tag a release for DemARK and update binder links(README.md) and requirements.txt with the econ-ark release, create a new release here: [on releases page](https://github.com/econ-ark/DemARK/releases)
  - This is a two-step process. First,[update the repository links](https://github.com/econ-ark/DemARK/commit/cf7f40feb59366110872732c5f453e2e343e995a) to fix the version of HARK.
  - After the release, [revert these links back](https://github.com/econ-ark/DemARK/commit/6cce34e9111f3d33e4e26e74fbad7ffb67a3c62b) so that DemARK floats its dependencies, especially with respect to HARK master.
- [x] [econ-ark website binder update] TODO
- [x] Bump up version on [econ-ark-feedstock](https://github.com/conda-forge/econ-ark-feedstock) to make it available through conda package manager. It can done manually via a PR against the recipe.yml file or wait for the bot to create a new PR automatically.

MNW notes:

- Need to `pip install build` and `pip install twine`
- MNW has stored his API token in his recovery codes file
- can't paste into terminal on Windows; user PowerShell and right-click to paste
- don't forget to attach binaries from /dist/ to the release
### Release in progress

**Tag: 0.10.dev1**

Steps:

One time setup steps:
- [x] get accounts transferred from OTS to us
- [x] determine appropriate [pre-release version name](https://packaging.python.org/guides/distributing-packages-using-setuptools/?highlight=release%20notes#pre-release-versioning)
- [x] label PRs that need release notes and @ their authors
- [x] create release notes text file (changes.md) (see [instructions](http://openmdao.org/twodocs/versions/latest/other/repo_guide/release_process.html))
- <s>work with OTS to determine which exactly which commit corresponds to 0.9.1 on PyPI</s> (turns out they don't know either - I think we'll be okay ballparking this)

Regular release steps:

- [x] Check that all PRs that should have "ready for next release" label do, ping authors for release notes as needed
- [ ] Collect release notes (see below), when finalized add to CHANGES.md and remove "ready for next release" label
- [ ] Bump version number in setup.py
- [ ] Submit PR to HARK master branch containing release notes & changes to setup.py
- [ ] Package & push to test PyPI 
- [ ] If above works, push to regular PyPI
- [ ] Tag release on Github and create new release here: [on releases page](https://github.com/econ-ark/HARK/releases/)

### Latest release

[0.9.1](https://pypi.org/project/econ-ark/0.9.1/) - July 19th, 2018 (last release under old naming schema)

### Release Notes for release in progress (when ready, copy & paste to changes.md)

HARK  
Version 0.10.dev1  
Release Notes  


# Introduction

This document contains the release notes for the 0.10.dev1 version of HARK. HARK aims to produce an open source repository of highly modular, easily interoperable code for solving, simulating, and estimating dynamic economic models with heterogeneous agents.

For more information on HARK, see [our Github organization](https://github.com/econ-ark).

## Changes

### 0.10.dev1

Release Date: 04-0?-2019

#### Major Changes

* Adds [tools](https://github.com/econ-ark/HARK/blob/master/HARK/dcegm.py) to solve problems that arise from the interaction of discrete and continuous variables, using the [DCEGM](https://github.com/econ-ark/DemARK/blob/master/notebooks/DCEGM-Upper-Envelope.ipynb) method of [Iskhakov et al.](https://onlinelibrary.wiley.com/doi/abs/10.3982/QE643), who apply the their discrete-continuous solution algorithm to the problem of optimal endogenous retirement; their results are replicated using our new tool [here](https://github.com/econ-ark/REMARK/blob/master/REMARKs/EndogenousRetirement/Endogenous-Retirement.ipynb). ([226](https://github.com/econ-ark/HARK/pull/226))
* Parameters of ConsAggShockModel.CobbDouglasEconomy.updateAFunc and ConsAggShockModel.CobbDouglasMarkovEconomy.updateAFunc that govern damping and the number of discarded 'burn-in' periods were previously hardcoded, now proper instance-level parameters. ([244](https://github.com/econ-ark/HARK/pull/244))
* Improve accuracy and performance of functions for evaluating the integrated value function and conditional choice probabilities for models with extreme value type I taste shocks. ([242](https://github.com/econ-ark/HARK/pull/242))
* Add calcLogSum, calcChoiceProbs, calcLogSumChoiceProbs to HARK.interpolation. ([209](https://github.com/econ-ark/HARK/pull/209), [217](https://github.com/econ-ark/HARK/pull/217))
* Improve the reporting of various impatience conditions in IndShockConsumerType. ([205](https://github.com/econ-ark/HARK/pull/205))
* Create tool to produce an example "template" of a REMARK based on SolvingMicroDSOPs. ([176](https://github.com/econ-ark/HARK/pull/176))

#### Minor Changes

* Moved old utilities tests. ([245](https://github.com/econ-ark/HARK/pull/245))
* Deleted old files related to "cstwMPCold". ([239](https://github.com/econ-ark/HARK/pull/239))
* Set numpy floating point error level to ignore. ([238](https://github.com/econ-ark/HARK/pull/238))
* Fixed miscellaneous imports. ([212](https://github.com/econ-ark/HARK/pull/212), [224](https://github.com/econ-ark/HARK/pull/224), [225](https://github.com/econ-ark/HARK/pull/225))
* Improve the tests of buffer stock model impatience conditions in IndShockConsumerType. ([219](https://github.com/econ-ark/HARK/pull/219))
* Add basic support for Travis continuous integration testing. ([208](https://github.com/econ-ark/HARK/pull/208))
* Add SciPy to requirements.txt. ([207](https://github.com/econ-ark/HARK/pull/207))
* Fix indexing bug in bilinear interpolation. ([194](https://github.com/econ-ark/HARK/pull/194))
* Update the build process to handle Python 2 and 3 compatibility. ([172](https://github.com/econ-ark/HARK/pull/172))
* Add MPCnow attribute to ConsGenIncProcessModel. ([170](https://github.com/econ-ark/HARK/pull/170))
* All standalone demo files have been removed. The content that was in these files can now be found in similarly named Jupyter notebooks in the DEMARK repository. Some of these notebooks are also linked from econ-ark.org.  ([229](https://github.com/econ-ark/HARK/pull/229), [243](https://github.com/econ-ark/HARK/pull/243))

#### Other Notes

* This release represents a change in the naming schema of our releases from *Major.Minor.Patch* to *Major.Minor.Dev*.  This new nomenclature prevents PyPI from installing our pre-releases/dev versions by default.
* Not all changes from 0.9.1 may be listed in these release notes.  If you are having trouble addressing a breaking change, please reach out to us.



### Release in progress

**Tag: 0.10.dev1**

Steps:

One time setup steps:
- [x] get accounts transferred from OTS to us
- [x] determine appropriate [pre-release tag](https://packaging.python.org/guides/distributing-packages-using-setuptools/?highlight=release%20notes#pre-release-versioning)
- [x] create release notes txt file (see [instructions](http://openmdao.org/twodocs/versions/latest/other/repo_guide/release_process.html))
- <s>work with OTS to determine which exactly which commit corresponds to 0.9.1 on PyPI</s> (turns out they don't know either - I think we'll be okay ballparking this)

Regular release steps:

- [x] Tag PRs that need release notes
- [ ] Collect release notes ([see below](https://github.com/econ-ark/OverARK/wiki/Release-History#release-notes-for-release-in-progress-when-ready-copy--paste-to-changesmd)), when finalized add to CHANGES.md
- [ ] Bump version number in setup.py and README
- [ ] Package & push to test PyPI 
- [ ] If above works, push to regular PuPI
- [ ] Tag release on Github and create new release here: [on releases page](https://github.com/econ-ark/HARK/releases/)

_Note: we'll have to put a warning on 0.10.dev1 release that the notes don't contain all changes.  I think a fair number of changes have been made over the last ten months through pushing directly to the repo, rather than submitting PRs, and those changes will be very hard to document._

Items for release notes:

*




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

* Add calcLogSum, calcChoiceProbs, calcLogSumChoiceProbs to HARK.interpolation. ([209](https://github.com/econ-ark/HARK/pull/209), [217](https://github.com/econ-ark/HARK/pull/217))
* Improve the reporting of various impatience conditions in IndShockConsumerType. ([205](https://github.com/econ-ark/HARK/pull/205))
* Create tool to produce an example "template" of a REMARK based on SolvingMicroDSOPs. ([176](https://github.com/econ-ark/HARK/pull/176))

#### Minor Changes

* Deleted old files related to "cstwMPCold". ([239](https://github.com/econ-ark/HARK/pull/239))
* Set numpy floating point error level to ignore. ([238](https://github.com/econ-ark/HARK/pull/238))
* Fixed miscellaneous imports. ([212](https://github.com/econ-ark/HARK/pull/212), [224](https://github.com/econ-ark/HARK/pull/224), [225](https://github.com/econ-ark/HARK/pull/225))
* Add basic support for Travis continuous integration testing. ([208](https://github.com/econ-ark/HARK/pull/208))
* Add SciPy to requirements.txt. ([207](https://github.com/econ-ark/HARK/pull/207))
* Fix indexing bug in bilinear interpolation. ([194](https://github.com/econ-ark/HARK/pull/194))
* Introduce parameter nanbool, an optional boolean input for LowerEnvelope (and related classes) to indicate whether to use max/min or nanmax/nanmin. ([193](https://github.com/econ-ark/HARK/pull/193), [236](https://github.com/econ-ark/HARK/pull/236), [237](https://github.com/econ-ark/HARK/pull/237))
* Update the build process to handle Python 2 and 3 compatibility. ([172](https://github.com/econ-ark/HARK/pull/172))
* Add MPCnow attribute to ConsGenIncProcessModel. ([170](https://github.com/econ-ark/HARK/pull/170))
* All standalone demo files have been removed. The content that was in these files can now be found in similarly named Jupyter notebooks in the DEMARK repository. Some of these notebooks are also linked from econ-ark.org.  ([229](https://github.com/econ-ark/HARK/pull/229), [243](https://github.com/econ-ark/HARK/pull/243))

#### Other Notes

* This release represents a change in the naming schema of our releases from *Major.Minor.Patch* to *Major.Minor.Dev*.  This new nomenclature prevents PyPI from installing our pre-releases/dev versions by default.
* Not all changes from 0.9.1 may be listed in these release notes.  If you are having trouble addressing a breaking change, please reach out to us.



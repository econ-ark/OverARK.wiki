This page lists the metrics that we're using to track the progress of the econ-ARK project as well as the current values for those metrics.

## Summary

| Priority | Category | Metric Name | Value | More Info | In Use |
| ------------- | ------------- | ------------- | ------------- | ------------- |------------- |
| Crucial  | Outputs  | Papers that use HARK | tbd  | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#papers-that-usecite-hark)  | no |
| Crucial  | Outputs  | Papers that cite HARK | tbd  | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#papers-that-usecite-hark)  | no |
| Crucial  | Outputs  | Number of REMARKs | tbd  | link  | no | 
| Crucial | Online Activity | Major contributors on Github | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#number-of-major-contributors-on-github) | no |
| Crucial  | Funding | Number of grants | 2  | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#number-of-grants)  |  yes |
| Crucial | Misc | Features added to HARK | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#features-added-to-hark) | no |
| Significant | Outputs |  Courses that teach HARK | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#courses-that-teach-hark) | no |
| Significant | Outputs |  Conference talks about HARK | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#conference-talks-about-hark) | no |
| Significant  | Outputs  | Number of DEMARKs | tbd  | link  |  no |
| Significant | Events | Events at central banks & government institutions | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#events-at-central-banks--government-institutions) | no |
| Significant | Events | Professional events | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#professional-events) | no |
| Significant | Online Activity | MyBinder usage | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#mybinder-usage) | no |
| Significant | Online Activity | Installations | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#pip--conda-installations) | no |
| Significant | Online Activity | Forks on Github | 65| [link](https://github.com/econ-ark/HARK/network/members) | yes |
| Significant | Online Activity | Issues submitted on Github | 119 | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#github-issues--prs) | yes |
| Significant | Online Activity | Average response time to Github issues | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#github-issues--prs) | no |
| Significant | Online Activity | PRs submitted on Github | 119 | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#github-issues--prs) | yes |
| Significant | Online Activity | Average response time to Github PRs | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#github-issues--prs) | no |
| Significant | Misc | % test coverage of HARK | tbd | [link](https://github.com/econ-ark/OverARK/wiki/Metrics#-test-coverage) | no |

### Metric Details

#### Papers that use/cite HARK

This list should be a subset of papers that cite HARK.  We find papers that cite HARK using a combination of Google Scholar, Web of Science and SCOPUS, and briefly read to determine whether they use or merely cite HARK and list them accordingly

Quick links to searches:
* [Google scholar "econ-ark"](https://scholar.google.com/scholar?hl=en&as_sdt=0%2C9&q=econ-ark&btnG=)
* [Google scholar for doi](https://scholar.google.com/scholar?hl=en&as_sdt=0%2C9&q=https%3A%2F%2Fdoi.org%2F10.5281%2Fzenodo.1001067&btnG=)

List of papers that use HARK (papers published up to [tbd, 3/?/2019]):

* 

List of papers that cite but do not use HARK (papers published up to [tbd, 3/?/2019]):

*

#### Number of major contributors on Github 

Current total: TBD

We still need to determine how we want to track this.  The simplest choice is just using [Github's contributor page for HARK](https://github.com/econ-ark/HARK/graphs/contributors) but this doesn't capture content of contributions and can't include non-code and non-HARK contributions, which will likely be significant.

Probably we should start by defining "major contribution"

#### Number of grants

Current total: 2

Grantors:
* Sloan
* Think Forward Initiative

#### Features added to HARK

Current total: TBD

As part of the release process, the release manager (current @shaunagm) checks in the release notes for additional economic modeling features and adds them here.  Submitters of pull requests will be asked to specify if their changes add any new features and/or families of features.  This metric therefore gets updated with each release.  To see features added over time, view the release notes for each version.

#### Courses that teach HARK

Current total: TBD

| Course Name  | Institution | Instructor | Term | Link to More Info |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| add content  |  add content  |  add content  |  add content  |  add content  | 

#### Conference talks about HARK

Current total: TBD

Conference talks about HARK should be listed on the econ-ark Google calendar.  Periodically, a team member will review the calendar and add listings here.

| Date  | Presenter | Venue | Talk Title | Link to More Info |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| add content  |  add content  |  add content  |  add content  |  add content  | 

#### Events

By events, we mean in-person meetings hosted by, run by, or dedicated in large part to discussing or working on HARK.  These can occur as part of a larger event, but are distinct from, say, giving a talk at a conference or meetup.

##### Events at central banks & government institutions 

Current total: TBD

##### Professional events

Current total: TBD

#### MyBinder Usage

Current total: TBD

#### Pip & Conda Installations

Current total: TBD

#### Github issues & PRs

Current totals: 119 (issues) and 119 (PRs)

Currently we're just getting all issues and PRs, but ideally we would distinguish between issues/PRs from core contributors and from the community.

Also we don't currently have an easy way to track how long the issues are open, although it should be fairly easy to write a script to calculate this via the Github API, and probably someone has already written a script that does this.

#### % test coverage

Current total: TBD

This will be easy enough to track once we build a test coverage check into our continuous integration pipeline.

## "Nice to have" metrics 

These may be added to the list above when the crucial and significant metrics have been worked through.

* Events 
  * Overall number of events, number of attendees, number of volunteer teachers and mentors
* Online activity
  * Website usage stats (separate from mybinder usage stats)
  * Total # of contributors on Github
  * Stars on Github
  * "Watchers" on Github
  * Mentions on social media
* Misc
  * Number of collaborating/partner projects or organizations
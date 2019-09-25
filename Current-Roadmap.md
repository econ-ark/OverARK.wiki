_Note: bolded individuals are “point people” for a given task, starred items are higher priority than non-starred items._

See [past roadmaps](https://github.com/econ-ark/OverARK/wiki/Past-Roadmaps) for details on past roadmaps.

# 3 Month Roadmap
End Date: August 31st 2019

## By Goal

### Improve testing
1. Research best practices for unit testing compute-heavy software. [SGM]
1. Get coverage of key HARK functions.*  [MNW; PKM, CDC and SGM will help as needed.]

### Improve documentation
1. Move documentation to ReadTheDocs, set up auto-updating, etc.* [SGM will manage contract with RTD]
1. Re-organize project information.* [SGM]
1. Create “how to use HARK” walkthrough using Jupyter notebook, based on content from the HARK Manual.  [MNW]

### Create and improve access to instructional content
1. Create comprehensive index of content in all of the repos and notebooks, probably on econark.org.* [SGM will manage contract with A-S]
1. Add 2 to 3 new “real” notebooks corresponding to papers which use HARK.*  [CDC]
1. Speed up loading of REMARKs using JupyterHub or alternative.* [SGM]

### Grow community
1. Create a community growth plan and priorities list.* [SGM]
1. Hire a community manager to implement growth plan. [SGM]
1. Raise awareness of toolkit through courses & presentations.* [CDC]

### Improve HARK functionality 
1. Add features to HARK re: risky investments and housing choice.* [PKM; CDC and MNW supporting]

### Misc
1. integrate Pablo’s student(s) with ongoing HARK development* [CDC]
1. recruit someone to replace Patrick* [CDC]
1. respond to SFF* [CDC]

## By Contributor

### CDC

Point person:

1. Add 2 to 3 new “real” notebooks corresponding to papers which use HARK.*  [CDC]
1. Raise awareness of toolkit through courses & presentations.* [CDC]
1. Integrate Pablo’s student(s) with ongoing HARK development* [CDC]
1. Recruit someone to replace Patrick* [CDC]
1. Respond to SFF* [CDC]

Participant:

1. Add features to HARK re: risky investments and housing choice.* [PKM; CDC and MNW supporting]
1. Get coverage of key HARK functions.*  [MNW; PKM, CDC and SGM will help as needed.]

### MNW

Point person:

1. Get coverage of key HARK functions.*  [MNW; PKM, CDC and SGM will help as needed.]
1. Create “how to use HARK” walkthrough using Jupyter notebook, based on content from the HARK Manual.  [MNW]

Participant:

1. Add features to HARK re: risky investments and housing choice.* [PKM; CDC and MNW supporting]

### SGM

Point person:

1. Research best practices for unit testing compute-heavy software. [SGM]
1. Move documentation to ReadTheDocs, set up auto-updating, etc.* [SGM will manage contract with RTD]
1. Re-organize project information.* [SGM]
1. Create comprehensive index of content in all of the repos and notebooks, probably on econark.org.* [SGM will manage contract with A-S]
1. Speed up loading of REMARKs using JupyterHub or alternative.* [SGM]
1. Create a community growth plan and priorities list.* [SGM]
1. Hire a community manager to implement growth plan. [SGM]

Participant:

1. Get coverage of key HARK functions.*  [MNW; PKM, CDC and SGM will help as needed.]

### PKM

Point person:

1. Add features to HARK re: risky investments and housing choice.* [PKM; CDC and MNW supporting]

Participant:

1. Get coverage of key HARK functions.*  [MNW; PKM, CDC and SGM will help as needed.]

# 6 Month Roadmap

End Date: August 31st 2019

### Improve testing
1. Full (>90%) unit test coverage for HARK.

### Improve documentation/instructional content
* Develop introductory sequences targeted to newcomers with specific skillsets (PhD students, faculty, etc)

### Improve HARK functionality (Think Forward grant)
* Integrate risky investment and housing choice features with each other

# 12 Month Roadmap

End Date: December 31st 2019

### Misc
* End Python 2 support

### Refactor HARK
* Refactor deep model structure
* Document new deep model structure

### Begin planning HARK 1.0
* Generate a design document for HARK 1.0.  What is the overarching structure, and what other frameworks would fit within it?  
   * Foundation for modeling improvements is Pablo's work on dolo/dolARK
   * Map out future "frameworks" besides HARK
      * Incorporate Jackie’s work with Mesa and agent-based modeling, and/or 

# More Distant Goals

The [REMARK](https://github.com/econ-ark/REMARK) repo is a start at defining a standard for reproducible results in computational economics, but only a start.  Eventually, we would like to have a system set up so that
1. People can submit a request for a project to be turned into a reproducible archive, and there will be an automated system that checks their submission to make sure that it satisfies a set of baseline criteria
   * The first version of these criteria will be identical to the criteria for the projected journal we are thinking of creating
   * Since that journal will start off as a clone of the [Journal of Open Source Software](https://joss.theoj.org/), we will adopt all of the requirements that are already in place for JOSS submissions
   * In addition to those requirements, we will need a system for creating a standalone archive that in principle anybody with a functioning computer could use to reproduce the results
1. The right technology for doing this is probably a Docker container
1. There are lots of thorny issues we will have to tackle if we want to make a system that can handle proprietary code and data.
   * We will put off those issues for now; the first version of the system should be designed to handle only open source projects using tools and languages with modern version control technologies (like python and julia)

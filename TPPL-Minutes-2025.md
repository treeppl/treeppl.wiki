# 03/126/2025
Participants: Emma, Fredrik, Gizem, Mariana, Stenio, Tim, Viktor P  \ \
Note-taker: Tim

- Papers related discussions
  - Update for Fredrik
  - Going through the reviewer comment  

# 26/11/2025
Participants: David, Gizem, Mariana, Stenio, Viktor S \
Note-taker: Tim

- Release procedure
  - Changing the building for Nix
  - Release-checklist on wiki
  - Keep benchmark data on both mac and linux
- Meeting logistics
- Update about the graph transformation

# 19/11/2025
Participants: David, Gizem, Stenio, Viktor P, Viktor S, Fredrik, Mariana, Emma, Jan \
Note-taker: Viktor P

- We went through the review summary, discussing points along the way
  - Many things are already in motion
  - Fredrik will go through the paper and the review and suggests a new structure for the paper (likely very similar to the current), then run it by Viktor S and Jan
- APF discussion
- Tim: https://github.com/treeppl/treeppl/pull/125
  - Viktor P will look a bit more in detail, then we like
- Erik: https://github.com/treeppl/treeppl/pull/123
  - We like
- Discussion on renaming from "score"
  - We want to do it, but we did not have time to reach a decision on what the new name(s) should be.

# 12/11/2025
Participants: David, Gizem, Stenio, Tim, Viktor P  \
Note-taker: Tim

- Reviewing process
  - Moving the technical part in the Supplementary Material
  - Hiding weight under function (like killParticule() instead of weight 0.)
- APF questions => Report to next week
- Make a new version of the package 
- Review of the PR still in pending
   - Ready to merge 114, 116 to 121
  - 112 : Add Contributor file and change the Licence to Contributor team
  - 113 : Need more thinking about set in a for loop
  - 103 : Merge conflict need to be resolved
- Website PR https://github.com/treeppl/treeppl.github.io/pull/25 => We like
- Writing a procedure to update the packaging (see https://github.com/treeppl/treeppl/wiki/Release-checklist)

# 05/11/2025
Participants: David, Emma, Erik, Gizem, Jan, Mariana, Stenio, Tim, Viktor S, Viktor P  \
Note-taker: Tim

- From miking side : https://github.com/treeppl/treeppl/pull/117 and https://github.com/treeppl/treeppl/pull/118 => We like
- treeppl-python update on doc and tests : https://github.com/treeppl/treeppl-python/pull/10
  - Installation instructions in getting started 
  - Direct link to the download the latest version
  - Move everything to treeppl.org
  - Test => we like
- Support geometric distribution : https://github.com/treeppl/treeppl/pull/120 => We like
- Questions about "score" as a name for pdf in TreePPL
  - Discussion for later
- Support for real2int manipulations : https://github.com/treeppl/treeppl/pull/121
  - Merge after closed review
- Temporary remove CLADS from the test suite : https://github.com/treeppl/treeppl/pull/119 => We like
  - Review of APF implementation
- Discussion about the TreePPL paper
- Miking workshop date

# 15/10/2025
Participants: Emma, Erik, Fredrik, Gizem, Mariana, Viktor P, Tim  \
Note-taker: Tim

- Erik : https://github.com/treeppl/treeppl/pull/116
  - Pigeons support in MCMC lightweight => we like
  - We want to put a constraint : `--pigeon-no-global` need `--pigeons` options 
- Interaction between Julia (Pigeons) and TreePPL
- Website : we lift distribution and inference method to upper level
- Agree to pull CLADS modifications after modification

# 08/10/2025
Participants: David, Fredrik, Gizem, Viktor P, Viktor S, Emma, Jan, Mariana \
Note-taker: Viktor P

- Emma: https://github.com/treeppl/treeppl/pull/114
  - We like
  - We will want to update this to not have a fixed alpha when we get discretized gamma distribution in TreePPL
- TreePPL release paper timeline discussion


# 01/10/2025
Participants: David, Fredrik, Gizem, Mariana, Viktor P, Viktor S, Tim \
Note-taker: Tim

- TreePPL retreat date
  - [Tovetorp](https://www.su.se/tovetorp-research-station/) Dec 16th in the morning and leaving Dec 18th around lunch
- TreePPL organization architecture => We agree (maybe we want to flag incompatibility with miking at TreePPL level)
- Language design (if semantics) => Single assignment design \
`var x : Real` \
`[...]` \
`set x = 1;`

# 25/09/2025

Participants: David, Gizem, Viktor P, Tim \
Note-taker: Tim

- If statement discussion, see https://github.com/treeppl/treeppl/issues/96#issuecomment-3302561433

# 17/09/2025

Participants: Emma, Jan, Mariana, Viktor P, Viktor S, Tim \
Note-taker: Tim

- If statement, see https://github.com/treeppl/treeppl/issues/96#issuecomment-3302561433.
- [PR 107](https://github.com/treeppl/treeppl/pull/107) we like modulo remove the range function if it's a duplication.
- [PR 103](https://github.com/treeppl/treeppl/pull/103) need to be compare with others ClaDS implementation before merging.
- Presentation : First version of Custom Distribution and Benchmark graphics.

# 03/09/2025

Participants: Emma, Fredrik, Gizem, Jan, Mariana, Viktor P, Tim \
Note-taker: Tim

- Review PR Partial application : https://github.com/treeppl/treeppl/pull/108 => We like
- Discussion about break in if statement
- Review PR Dist class : https://github.com/treeppl/treeppl/pull/109 => We like
- Minor issues with GitHub checks

# 28/08/2025

Participants: Emma, David, Fredrik, Gizem, Mariana, Viktor P, Tim \
Note-taker: Tim

- PR & Website discussion https://github.com/treeppl/treeppl.github.io/pull/21 : We like
  - Remove the references to the compiler
  - Reorganize R & Python section
  - Use MIT license for TreePPL
- Erik's PR : https://github.com/treeppl/treeppl/pull/107 : We like
- **Moving the TreePPL meeting to Wednesday at 11h**
- Try to push TreePPL's paper before the end of the year
- Language design proposals :
  - Extracting data from if : https://github.com/treeppl/treeppl/issues/96
    - Let x = if {...} ;
  - Explicit partial application : https://github.com/treeppl/treeppl/issues/97
    - Just for function
  - Custom distribution : https://github.com/treeppl/treeppl/issues/100
    - Have a custom type

# 21/08/2025
Participants: Emma, Fredrik, Gizem, Mariana, Viktor P, Tim \
Note-taker: Tim

- Update to follow Miking change https://github.com/treeppl/treeppl/pull/105 => We like
- Folders and data organization https://github.com/treeppl/treeppl/pull/104 => We like but
  - Change to hostrep name 
  - Add test to data name
- Website discussion https://github.com/treeppl/treeppl.github.io/pull/20 => We like but
  - Reorganize contributor section
  - Add the result of --help in inference method
  - Change Cheat sheat to language overview
- Next PR for the website 
  - Changing Python and R Env emplacement
- Moving meeting date => Research new date
- TreePPL workshop in End of January

# 14/08/2025
Participants: David, Viktor P, Gizem, Emma \
Note-taker: Emma

- Presentation of the new benchmarking suite by Viktor P. This will be a new repo, and updates from now on via PRs.  
We like, and these are action points:
  - We need to put together a list of model outputs from other tools to be used as baselines/comparison. 
  - Need to go through more thoroughly how we compare (performance and accuracy).
  - How can it be automated? Time-wise it should complete in around 1 day.
- Turing.jl: see webpage [turinglang.org](https://turinglang.org/ ) and new [publication](https://doi.org/10.1145/3711897) out. Very relevant work. Gizem and Viktor P will look into and test.

# 26/06/2025
Participants: David, Fredrik, Gizem, Mariana, Tim \
Note-taker: Tim

- Meeting Summer Break : 02 July - 07 august include
- Update the web site : installation manual for Python and R package
- Postmortem discussion (SMC and MCMC)

# 19/06/2025
Participants: David, Emma, Fredrik, Gizem, Mariana, Viktor P, Viktor S, Tim \
Note-taker: Tim

- PR Webpage 
  - https://github.com/treeppl/treeppl.github.io/pull/19 : Agree under conditions.
  - Adding models exemples
  - Inclusion of new implementation Clads2.
- https://github.com/treeppl/treeppl/pull/102 : Agree.
- TreePPL presentation 

# 5/06/2025

Participants: David, Emma, Jan, Mariana, Gizem, Viktor P, and Viktor S \
Note-taker: Tim

- Goto the issues and close next week the ones who are already solved
- Syntax discussion : 
  - Parametric polymorphism : Explicit
  - Syntax of function type : function sapply[A,B](s : A[], f : Function(A) => B) => B [] {}
  - Mandatory return type

# 22/05/2025

Participants: Erik, Jan, Gizem, David, Viktor P \
Note-taker: Viktor P

PRs
- Tim&Viktor P: https://github.com/treeppl/treeppl.github.io/pull/16
  - Was merged as an urgent PR
  - Adopt Fredrik's changed formulation (Viktor will make new PR and merge it), then we like
- Viktor P: https://github.com/treeppl/treeppl/pull/95
  - More syntax discussion. Viktor P will present options to vote on for next meeting
  
Discussion:
- Sync on documentation updates
- Viktor P: https://github.com/treeppl/treeppl/issues/97
  - We like the basic ideas, but will probably not adopt the more advanced versions
  - Viktor will present options to vote on for next meeting

# 15/05/2025

Participants: Mariana, Fredrik, Emma, Erik, Viktor S, Gizem, Tim \
Note-taker: Tim

- Erik's project.
- Isabel presentation of TreePPL, at Evolution meetings in Georgia.
- TODO list for June.
- Website discussions.

# 08/05/2025

Participants: Mariana, Emma, Jan, Erik, Viktor S, Gizem, David \
Note-taker: Viktor P

- We like the policy proposals from the documentation meeting
- Put documentation structure in a [discussion](https://github.com/treeppl/treeppl/discussions/98)

## PRs
- Viktor P: https://github.com/treeppl/treeppl/pull/94
  - We like
- Viktor P: https://github.com/treeppl/treeppl/pull/95
  - We didn't quite have time to go through it fully, and there are still question marks remaining on syntax, thus we leave it for now and do further discussion offline


# 05/05/2025

Extra meeting regarding documentation.

Participants: David, Fredrik, Emma, Mariana, Gizem, Viktor P, and Viktor S \


## Policy
- Only publish mature pages
- Use PRs as a way to update the webpage
- Have very little "README" on Github, and instead link to the TreePPL webpage

## Things to do now
- Update funding
- Update "Meet the Team"
- Separate discussion about the landing page
- Improve the overall installation 


## Structure at the top-level menu

* TreePPL 
  - Landing page
  - Should include what kind of problems TreePPL solves

* Installation
  - Stand-alone page, not linked to the tree
  - How to cite TreePPL
  - License information

* Documentation
   - Tutorials
     + Getting started
     + How to contribute with a tutorial
     + Using diversification models 
   - Model examples
     + List of all models relevant for biologists…
   - Language Reference
     + Language constructs
     + Distributions
     + Inference methods
     + Standard library
   - System
     + Compiler overview

* Publications 
  - Include this page when we have relevant publications

* Contributors
  - Current core team
  - Contributors
  - How to become a contributor



# 16/04/2025

Participants : Erik, Fredrik, Mariana, Tim, Viktor P. \
Note taker : Tim

- PR accepted - [#90](https://github.com/treeppl/treeppl/pull/90) [#91](https://github.com/treeppl/treeppl/pull/91)
  - Next week discussion about `thin-period` option name.
- Discussion about the debug information.
- Question about Mac compatibility.

# 10/04/2025

Participants : David, Fredrik, Gizem, Tim, Viktor P., Viktor S. \
Note taker : Tim

- Discussion about the use of [tapestree](https://www.juliapackages.com/p/tapestree) in the Benchmark
- Bug hunting resolution
- Status Update
-- New flags (options) implementation
- Need to finish the meeting 5 minutes earlier

# 03/04/2025

Participants : David, Emma, Erik, Fredrik, Gizem, Jan, Mariana, Tim, Viktor P., Viktor S. \
Note taker : Tim

- Organization of TreePPL repository
  - 1 model per directory + data in a sub-directory
  - Run and compile command put in README
- Benchmark framework project (see discussion [#89](https://github.com/treeppl/treeppl/discussions/89))
- Metabarcoding model - inference speed with SMC (see discussion [#88](https://github.com/treeppl/treeppl/discussions/88))
- Better way to specify flags in TreePPL

# 27/03/2025

Participants : David, Emma, Erik, Fredrik, Gizem, Jan, Mariana, Tim, Viktor P. \
Note taker : Tim

- int2float in JSON (see discussion [#85](https://github.com/treeppl/treeppl/discussions/85))
- Distributions missing in TreePPL (see discussion [#87](https://github.com/treeppl/treeppl/discussions/87))
- Debbuging experience (see discussion [#86](https://github.com/treeppl/treeppl/discussions/86))
- Mac installation => Docker Image
- Can TreePPL observe an arbitrary expression?

# **13/03/2025**

Participants : David, Erik, Gizem, Jan, Mariana, Tim, Viktor P. \
Note taker : Tim

- PR presentation (accepted)
  - See [Tensor to matrix](https://github.com/treeppl/treeppl/pull/84)
- Question about development organization
  - Use pertinent branches from developer fork if urgent features are needed
- Explicit drift kernels feature presentation by Viktor P
- Less used inference methods
  - Keep only methods that pass tests

# **06/03/2025**

Participants : David, Emma, Erik, Gizem, Mariana, Tim, Viktor P., Viktor S. \
Note taker : Tim

- PR presentation (accepted)
  - See [Update following Miking-change](https://github.com/treeppl/treeppl/pull/82), [Operator overloading](https://github.com/treeppl/treeppl/pull/83)
- Plan a special meeting about standard library design (see discussions #...)
- Discussions to integrate TreePPLr and TreePPL-python test in TreePPL test framework

# **20/02/2025**

Participants : David, Emma, Erik, Gizem, Jan, Mariana, Tim, Viktor P., Viktor S. \
Note taker : Tim

- Status update
- Language design
  - See [Drift Kernel](https://github.com/treeppl/treeppl/issues/80), [Operator overloading](https://github.com/treeppl/treeppl/issues/81)
- Inference Algorithm last update

# **13/02/2025**

Participants : David, Emma, Erik, Gizem, Tim, Viktor P., Viktor S. \
Note taker : Tim

- Organization of the Minutes
  - Minutes will be lighter = agenda and decisions
- Last updates on testing system
- Benchmark framework proposition
  - Report to ~~next~~ few week (see discussions [#89](https://github.com/treeppl/treeppl/discussions/89))

# **06/02/2025**

Participants : David, Erik, Gizem, Tim, Viktor P., Viktor S. \
Note taker : Tim

# Work prioritization proposal (see discussion [#79](https://github.com/treeppl/treeppl/discussions/79)):
  - Tim and Viktor P. are fairly confident they need to do the first three items on the list in that order.
  - Viktor P. = repeatability, Tim = gather the data and forge the test for efficiency.
  - Installation discussion : 
    - Tim : not a prioritity => the language is not simple enough to be handled by unfamiliar users and so the installation difficulty is not a problem for this type of user.
    - Viktor S:
      - Installation needs to be prioritized to accommodate users who want to use predefined models on own data (not power users)
      - Disagrees that the language is not simple: more precise formulation is not feature-complete, but in terms of simplicity, TreePPL rivals WebPPL and has been designed to be simpler than e.g. STAN or Birch
  - Agreement between the people present that proposal is a good work base for the next months but need a discussion with Fredrik to finalize the validation.

# Others topics
- Urgent Pull request needs to be straight forward so no need to present it = In the case of not straight forward patch, use a fork and normal PR review.
- Slack channel (meeting, PR, PR-urgent) invitation for all TreePPL project members.
- Proposition : Have 1h TreePPL meeting => Advantage : keep the confort of Kista's Ada room video-conference material and lighten the agenda of the participant. 
  - discussion about what is written in the agenda during this first hour.
  - other technical discussions can happen after in another room.
- Presentation by Viktor P. of the change in miking-dppl compiler to match the change in miking compiler
  - See draft [#192](https://github.com/miking-lang/miking-dppl/pull/192)
  - Discussions about the non support of Auto-differentiation. Discussion with miking team needed.
  - Move RootPPL code to an unsupported branch which will be compatible with an older version of miking.

# **28/01/2025**

Participant : David, Emma, Fredrik, Gizem, Jan, Mariana, Tim, Viktor P., Viktor S. \
Note taker : Tim

## Coordination 
- Goal : Have a collective agreement on the working procedure
- Agree we need only one maintainer for all the TreePPL project
- Maintainer : 
  - Checking for merging conflict, broken test, ...
  - Have the write access for all the repository
  - Maintainer not equal main developer
- For the Web site, one PR dev and one proof reader
- PR proposal week limit Tuesday at 23:59 
- Create a urgent PR channel for broken link or fixing a bug
- Maintainer : Viktor P.
- TreePPL meting channel can be use for organize other meeting than weekly TreePPL meeti

## Work prioritization
Presentation of the https://github.com/treeppl/treeppl/discussions/79 and discussion about it
- Question about the Windows base user : How widely is this base expected to be ?
- Changes in the TreePPL Language need to be driven by the user needs
- Question about how change in the code base will impact the viability of the TreePPL paper

Next meeting : presentation of a work prioritization proposal and discussion about it.

# **16/01/2025**

Participant : Fredrik, Gizem, Tim, Viktor P. \
Note taker : Tim

- Report of Viktor P. work, see Viktor P. presentation (in coming).
- Update to Fredrik.
- Confirmation for the 28th and decision to cancel the 23th TrePPL meeting.
- Organisation of 2 meeting with Alex Bouchard.
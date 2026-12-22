# 17/12/2026
Participants : Erik, Fredrik, Marianna, Tim, Viktor P.
Note-taker : Tim

- PR 
  - TreePPL
    - [PR 185](https://github.com/treeppl/treeppl/pull/185) : moving from owl
      - slower for univariate distribution
      - faster for multivariate distribution
      - support only float matrices for now
      - Change : RateMatrix to RevRateMatrix, look at matrixMeanf
      - we like

- Next meeting the 14th of January, god jul and happy new year

# 10/12/2026
Participants : Fredrik, Marianna, Stenio, Tim, Viktor P. \
Note-taker : Tim

- PR
  - TreePPL
    - [PR 184](https://github.com/treeppl/treeppl/pull/184) : Replace let by val
      - need to work on a alignment analysis
      - we like
  - Website
    - [PR 63](https://github.com/treeppl/treeppl.github.io/pull/63) : Fix treepplr installation
      - indentation and we like
  - mi-stat
    - [PR 3](https://github.com/miking-lang/mi-stats/pull/3) : Using distribution from STAN
      - edges cases : discuss with STAN
      - write on the website
      - We like

- In the paper we need to talk about the alignment point
- SMC behavior :
  - add warning if all particles died
- Dev instruction
  - Write broken -> Tim

# 03/12/2026
Participants : Erik, Fredrik, Marianna, Tim, Viktor P. \
Note-taker : Tim

- PR
  - TreePPL
    - [PR 183](https://github.com/treeppl/treeppl/pull/183)  : Increase rejection default settings for test
      - like it
    - [PR 182](https://github.com/treeppl/treeppl/pull/182) : Fix quote in make
      - like it
    - [PR 181](https://github.com/treeppl/treeppl/pull/181) : new host rep version 
      - tmp solution
      - like it

- TreePPL paper exemple discussion
  - host-rep : docker image => zenodo 

- AI usage (inventory and perspectives)
  - Can be use to flag our flaw

- Floating point absolute value (abs) to implement => Tim
- MCMC : discussion for using incremental printing as unique option for MCMC 

# 26/11/2026
Participants : David, Erik, Fredrik, Marianna, Stenio, Tim, Viktor P. \
Note-taker : Tim

- Try to use LLM to generate TreePPL model for testing purpose
- Push "test models" out of lib => test/models
- Revising the paper => direct benchmark result online on the website
- treepplr related discussions

# 19/11/2026
Participants : Erik, Fredrik, Marianna, Stenio, Tim, Viktor P. \
Note-taker : Tim

- Naming convention : TreePPL, trepplr, treeppl-python
- Presentation of the val semantics
  - checking error messages
- Parsing of the host rep model

# 12/11/2026
Participants: Erik, Tim, Viktor P.\
Note-taker : Tim

- [Discussion : Propose replacing let with val](https://github.com/treeppl/treeppl/discussions/175#discussioncomment-19439676)
  - approved 
## PR 
- TreePPL :
  - [PR 178](https://github.com/treeppl/treeppl/pull/178) 
    - remove the mcmc from the flag
    - we like

# 05/11/2026
Participants: David, Erik, Tim, Viktor P.

- Project Name Formatting (Report to next week)
- Pull Request: [changelog](https://github.com/treeppl/treeppl.github.io/pull/62)
  - Discussion for each repo 
- "For Loop Proposal": https://github.com/treeppl/treeppl/discussions/175
  - Utilize shadowing to resolve "if" and "for" statements.
  - Introduce the concept of "Function scope."
  - Assign one type per variable.
  - Ensure variables are always available.
  - Propose replacing let with val (see [here](https://github.com/treeppl/treeppl/discussions/175#discussioncomment-19439676)).
- Repository Cleanup at https://github.com/treeppl
  - miking/miking-dppl/treepplr_lfs: Remove.
  - treeppl-utils-python: Set to private.
  - treeppl-vscode: Archive (if reversible; otherwise, update README).
  - .github: Depend on the future status of CHANGELOG.


# 08/10/2026
Participants: Erik, Fredrik, Marianna, Stenio, Tim, Viktor P.\
Note-taker : Tim

- Bug report : MCMC and new testing system.
  - Correctness test implemented (use Python for handling). 
  - Verify test suite interaction and non-nix compatibility them we like.
- Owl replacement: Current progress. 
  - Have a working self-contained treePPL with Normal from STAN. 
  - Check Bernoulli implementation with Claude.
- macOS compatibility:
  - Remove Owl compilation optimization flags (will be purged when Owl will be replace).
- Changelog: 
  - Allowing versions for treeppl, treepplr, and treeppl-python to diverge. 
  - Create 3 pages, each with its own CHANGELOG.md pulling from the project root.
- GitHub repositories (cleaning): treeppl, treepplr, treeppl-python, [treeppl.github.io](http://treeppl.github.io/).
- Release paper: Draft due next Thursday morning.

# 24/09/2026
Participants: David, Erik, Fredrik, Tim, Viktor P. \
Note-taker : Tim

- Decision regarding versioning among treeppl, trepplr, and treppl-python
  - See [Discussion](https://github.com/treeppl/treeppl/discussions/171)

- Replacement of Owl: Renaming distributions to align with STAN standards
  - Adhering to STAN standards will provide access to their documentation
  - Implement changes via 1 PR at a time
  - Check the license

- Organization for the TreePPL workshop

# 17/09/2026
Participants: David, Erik, Marianna, Tim, Viktor P.

## Discussion
- Version control between treeppl, trepplr, treppl-python
  - Have same first 2 numbers but the last one can differ between treeppl, trepplr, treppl-python
  - Proposal to discuss [here](https://github.com/treeppl/treeppl/discussions/171)
- Owl replacement
  - Make library with _one_ distribution, replace it, figure out parameterization, tests, documentation, etc. This should get a standardized workflow, which we document.
  - Replace one distribution at a time, following and updating the workflow.
  - Eventually look at matrices.

# 10/09/26
Participants: Eric, Mariana, Stenio, Tim, Viktor P.\
Note-taker: Tim

## PRs

- treepplr
  - [PR 30](https://github.com/treeppl/treepplr/pull/30)/[PR 31](https://github.com/treeppl/treepplr/pull/31) : Fix parser/Better output
    - Adding test

- TreePPL
  - [PR 169](https://github.com/treeppl/treeppl/pull/169) : Add all function
    - Check if can be uplift it from miking
    - Then we like
  - [PR 170](https://github.com/treeppl/treeppl/pull/170) : Loader update
    - Propagate change from miking side
    - We like

## Discussion

Versifying : Search for CRAN and Pip standard.
Write about the purpose we want to.

# 03/09/26
Participants: Fredrik, Mariana, Stenio, Tim, Viktor P., Erik
Note-taker: Viktor P.

## PRs

- Stenio: https://github.com/treeppl/treepplr/pull/30
  - Needs a rebase or other form of merge conflict resolution
  - Then we like
- Stenio: https://github.com/treeppl/treepplr/pull/31
  - When outputting multiple `.json` files, put the number before the extension
  - Then we like
  - There are more things to solve about parsing data from tpplc to r, but this is a step in the right direction

## Discussion

There are likely a number of functions and types used in our models that could probably benefit from being in the standard library and more generally available.

Paper updates, remaining examples seem to be coming along.

# 11/06/2026
Participants: David, Fredrik, Marianna, Stenio, Tim, Viktor P.\
Note-taker : Tim

- PR
  - TreePPL
    - [PR 166](https://github.com/treeppl/treeppl/pull/166) : Better error message
      - We like
    - [PR 162](https://github.com/treeppl/treeppl/pull/162) : Proper uses of TmOpaque
      - We like
    - [PR 163](https://github.com/treeppl/treeppl/pull/163)/[PR 245](https://github.com/miking-lang/miking-dppl/pull/245) : Apf iterations control
      - Include a warning output
      - treepplr, treeppl-python need to be update to calculate the bias rate
      - We like
    - [PR 167](https://github.com/treeppl/treeppl/pull/167) : Make the pigeons test less precise
      - We like
    - [PR 165](https://github.com/treeppl/treeppl/pull/165) : Add --version flag
      - We like
    - [PR 156](https://github.com/treeppl/treeppl/pull/156) : New host repertoire version
      - Wait proper presentation
  - Treepplr
    - [PR 29](https://github.com/treeppl/treepplr/pull/29) : Test suite env
      - Agree
    - [PR 13](https://github.com/treeppl/treepplr/pull/13) : Threading
      - Need to update the parsing
  - Website
    - [PR 40](https://github.com/treeppl/treeppl.github.io/pull/40) : Model documentation
      - Is GitHub action does the right things ?
      - Agree
    - [PR 59](https://github.com/treeppl/treeppl.github.io/pull/59) : Generate reference documentation
      - Agree
- Paper push next week
- Discussion about versioning system

# 11/06/2026
Participants: David, Fredrik, Marianna, Stenio, Tim, Viktor P.\
Note-taker : Tim

- Paper review for the release
  - Publication push to September
- Slack Storage policy
  - We stay until we can't
- PR
  - TreePPL
    - [PR 157](https://github.com/treeppl/treeppl/pull/157) : Pigeons testing
      - Add script to test the Pigeons flags
      - We like
    - [PR 158](https://github.com/treeppl/treeppl/pull/158) : Use external log gamma
      - We like
Meetings are paused until second half of August.

# 04/06/2026
Participants: Mariana, Stenio, Viktor P.

PRs
- TreePPL
  - Update to [PR 153](https://github.com/treeppl/treeppl/pull/153), split out tree changes to a new PR
  - [PR 154](https://github.com/treeppl/treeppl/pull/154)
    - we like
  - [PR 155](https://github.com/treeppl/treeppl/pull/155)
    - we like
- TreePPL Python
  - [PR 21](https://github.com/treeppl/treeppl-python/pull/21)
  

# 28/05/2026
Participants: David, Marianna, Stenio, Tim, Viktor P.\
Note-taker : Tim

PR
  - TreePPL
    - [PR 152](https://github.com/treeppl/treeppl/pull/152) : Correction test-suite
      - we like
    - [PR 153](https://github.com/treeppl/treeppl/pull/153) : Restructuring stdlib
      - change on distribution : change captureObserve for pdf/pmf 
      - question about Message
        - keep it until it break
      - then we like

Treeppl paper 

# 21/05/2026
Participants: Emma, Stenio, Tim, Viktor P.\
Note-taker : Tim

PR
  - TreePPL
    - [PR 151](https://github.com/treeppl/treeppl/pull/151) : Correction data-augmentation
      - TODO : Add on the changelog
      - we like

Emma update (see Slack message)\
Library update\
treepplr new arch update

# 07/05/2026
Participants: David, Emma, Fredrik, Jan, Tim, Viktor P.\
Note-taker : Tim

PR
  - TreePPL
    - [PR 150](https://github.com/treeppl/treeppl/pull/150) : Test-suite
      - we like

Paper update\
Library discussion

# 16/04/2026
Participants: Emma, Stenio, Tim, Viktor P.

PR
  - TreePPL 
    - [PR 147](https://github.com/treeppl/treeppl/pull/147) Augmented-data :
      - check the name 
      - we like
    - [PR 135](https://github.com/treeppl/treeppl/pull/135) Flag update :
      - we like
    - [PR 146](https://github.com/treeppl/treeppl/pull/146) Test spec :
      - have a test tools
      - direct live test
      - can test a specific file
      - can construct a test framework
      - we like
    - [PR 138](https://github.com/treeppl/treeppl/pull/138) Standard library discussion :
      - See [conversation](https://github.com/treeppl/treeppl/discussions/148)

# 02/04/2026
Participants: David, Stenio, Tim, Viktor P.

- Call for the next meeting cancellation
PR 
  - treepplr
    - [PR 9](https://github.com/treeppl/treepplr/pull/9) : New architecture
      - we like
    - [PR 10](https://github.com/treeppl/treepplr/pull/10) : New tutorial
      - we like

# 26/03/2026
Participants: Emma, Fredrik, Jan, Stenio, Tim, Viktor P.

PR 
  - TreePPL website
    - [PR 46](https://github.com/treeppl/treeppl.github.io/pull/46) New front page :
      - Agree to merge
    - [PR 47](https://github.com/treeppl/treeppl.github.io/pull/47) Changelog update :
      - Resolve merging conflict,
      - Move the line "Add to math" to Added
      - Agree to merge
  - TreePPL
    - [PR 138](https://github.com/treeppl/treeppl/pull/138) New Models :
      - Change have been made 
      - Import `src/math.tppl` on qt model to pass the test
      - Test again
      - Agree to merge if test succed
    - [PR 144](https://github.com/treeppl/treeppl/pull/144) Readme for host-rep :
      - Agree to merge if Marianna agree
  - treeppl-python
    - [PR 18](https://github.com/treeppl/treeppl-python/pull/18) New Interface
    - Agree to merge

TODO 
  - Change the highlight management on the website
  - Clean the lib on TreePPL base on the recent change of corePPL

Discussion about the rework of TreePPL flags

# 12/03/2026
Participants: Emma, Erik, Fredrik, Mariana, Tim, Viktor P.\
Note-taker: Tim & IA

- PR 
  - TrePPL
   - PR 142, 143 => Agree to merge
- Öland Meeting Organisation
- Project Status Updates
- Upcoming visitor

# 26/02/2026
Note-taker: IA

- treeppl-python & treepplr
  - Package API Design and Format
  - Compilation vs Runtime Parameters
  - Data Type Handling and Serialization
  - Convergence Diagnostics
  - Testing and Model Support
- Workshop Timeline

# 19/02/2026
Participants: Emma, Erik, Fredrik, Tim, Viktor P.\
Note-taker: Tim.

- PR
  - TreePPL website
    - [PR 42 :)](https://github.com/treeppl/treeppl.github.io/pull/42) Add changelog :
      - Will be use to publicize all the new feature/bug remove relevant for TreePPL users (CorePPL and Miking include)
      - need to be manually update at each relevant PR
      - Agree to merge after English corrections
  - [PR 135](https://github.com/treeppl/treeppl/pull/135) Update flag (discussion):
    - wait for [Miking-dppl PR](https://github.com/miking-lang/miking-dppl/pull/223) and TreePPL equivalent PR to be merge
- Check and update TODOlist for the paper
- Static and dynamic options
  - impact on diversification models ?

# 12/02/2026
Participants: Erik, Fredrik, Jan, Stenio, Tim, Viktor P., Viktor S.\
Note-taker: Tim.

- Owl doesn't seems to compile on Mac
- Data augmentation algorithm
  - need a inference interface in TreePPL at the end
- [Design discussion](https://github.com/treeppl/treeppl/discussions/131)

# 05/02/2026
Participants: Emma, Erik, Fredrik, Mariana, Tim, Viktor P.\
Note-taker: Tim.

- PR 
  - TreePPL
    - [PR 136](https://github.com/treeppl/treeppl/pull/136) Add infer time : 
      - Need to print on std error channel
      - Change the output name
      - Agree to merge
  - treepplr
    - [PR 8](https://github.com/treeppl/treepplr/pull/8) Restructuring of the package : 
      - Pass the test
      - Merge
  - Website
    - [PR 39](https://github.com/treeppl/treeppl.github.io/pull/39) Add checks for broken links : 
      - Agree to merge
    - [PR 40](https://github.com/treeppl/treeppl.github.io/pull/40) Model documentation :
      - Waiting for changes to be implement 
    - [PR 41](https://github.com/treeppl/treeppl.github.io/pull/41) Update R interface page : 
      - Base on trepplr PR 8
      - Agree to merge when PR 8 merge

# 29/01/2026
Participants: Emma, Erik, Fredrik, Jan, Mariana, Stenio, Tim, Viktor P.\
Note-taker: Tim/AI.

### AI Recording and Data Storage Decision
- Team agreed to continue using AI recording/transcription for meetings

- PR
  - TreePPL
    - [PR 112](https://github.com/treeppl/treeppl/pull/112) License Updates : 
      - Current PR will remove GitHub address and update year before merging
      - Agree to merge
    - [PR 113](https://github.com/treeppl/treeppl/pull/113) If Improvements :
      - Test cleanup needed for removed "when" functionality
      - Agree to merge
    - [PR 134](https://github.com/treeppl/treeppl/pull/134) MCMC Printing Bug Fix :
      - Agree to merge
    - [PR 135](https://github.com/treeppl/treeppl/pull/135) Flags Renaming and Restructuring :
      - Will break Pigeons 
      - Waiting until next week
  - treeppl-python
    - [PR 14](https://github.com/treeppl/treeppl-python/pull/14) Python 3.14 changed tar : 
      - Agree to merge
    - [PR 15](https://github.com/treeppl/treeppl-python/pull/15) Resample flag default :
      - Agree to merge
    - [PR 16](https://github.com/treeppl/treeppl-python/pull/16) Tpplc control : 
      - Agree to merge
  - WebSite
    - [PR 38](https://github.com/treeppl/treeppl.github.io/pull/38)  Distributions page : 
      - Agree to merge
    - [PR 39](https://github.com/treeppl/treeppl.github.io/pull/39) Model library restructuring :
      - Discussion about removing preamble from READMEs since script can add it during copy
      - Auto generate the index.md file
      - Agree to merge

# 21/01/2026
Participants:  Emma, Erik, Fredrik, Mariana, Stenio, Tim, Viktor P.\
Note-taker: Tim/AI.
- PR
  - TreePPL
    - [PR 112](https://github.com/treeppl/treeppl/pull/112) Licence Update : Check with sciLife about proper contributor listing format check with David for additional review
    - [PR 111](https://github.com/treeppl/treeppl/pull/111) GitHub Actions and Testing Infrastructure : PR approved and ready to merge
  - WebSite
    - [PR 28](https://github.com/treeppl/treeppl.github.io/pull/28) Pigeons Tutorial : Need to be test by Tim then merge
    - [PR 36](https://github.com/treeppl/treeppl.github.io/pull/36) Documentation Restructuring : PR approved and ready to merge
    - [PR 37](https://github.com/treeppl/treeppl.github.io/pull/37) Mac Installation Instructions : 
      - Instructions as to specify safer direct path for symbolic link removal instead of using `which` commane
      - Removed `-y` flag from opam initiation as it causes problems on Mac
      - PR approved then merge
    - [PR 35](https://github.com/treeppl/treeppl.github.io/pull/35) Troubleshooting Page : 
      - PR approved and ready to merge
    - [PR 33](https://github.com/treeppl/treeppl.github.io/pull/33) Language Reference Edits : 
      - PR approved and ready to merge
- R and Python Package Discussion
  - Installation Process
  - R Package Development
  - Compiler Help Integration
  - Mac Signing Issue
- Planning and Next Steps

# 14/01/2026
Participants: Emma, Erik, Fredrik, Jan, Mariana, Stenio, Tim, Viktor P.\
Note-taker: Tim/Viktor P.

- Modifing meeting timing : Thursday afternoon 14h-15h.
- PR in pending :
  - TreePPL
    - [PR 103](https://github.com/treeppl/treeppl/pull/103) Outdated Will be replaced with a new PR, 
    - [PR 111](https://github.com/treeppl/treeppl/pull/111) Leave for now, fix later
    - [PR 112](https://github.com/treeppl/treeppl/pull/112) Viktor P will Update year and switch license attribution to contributors, link to github auto thing
      - Remaining question: what happens to contributors to, e.g., python or r packages?
    - [PR 113](https://github.com/treeppl/treeppl/pull/113) Waiting for proper solution to if and extracting data from for
    - [PR 125](https://github.com/treeppl/treeppl/pull/125) Short time to look it through, then we like => Wait for the merging on miking-dppl side
    - [PR 127](https://github.com/treeppl/treeppl/pull/127) We like
    - [PR 129](https://github.com/treeppl/treeppl/pull/129) Viktor P needs to look at it, make it actual code
  - TreePPL website
    - [PR 24](https://github.com/treeppl/treeppl.github.io/pull/24) we like
    - [PR 27](https://github.com/treeppl/treeppl.github.io/pull/27) we like
    - [PR 28](https://github.com/treeppl/treeppl.github.io/pull/28) Tim will try following the instructions 
      - Waiting for the pigeons pr to get merged then merge
  - treeppl-python
    - [PR 24](https://github.com/treeppl/treeppl-python/pull/2) Closed, no longer relevant
    - [PR 24](https://github.com/treeppl/treeppl-python/pull/8) Closed, no longer relevant
  - treepplr
    - [PR 24](https://github.com/treeppl/treepplr/pull/6) Spurious `}` should be removed
      - Then we like
- TreePPL paper :
    - Fredrik TODO list as guide for the paper
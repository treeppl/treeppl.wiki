# 2024‐01‐08

Participants: Emma, Mariana, Viktor S, Jan  
Note-Taker: Jan
​
1. **CorePPL Features and RootPPL Discussion:**
   - Jan raised a question regarding the implementation of new features in CorePPL that are needed for TreePPL.
   - The discussion included whether these should also be supported by / implemented in RootPPL.
   - Decision: Postponing the discussion until David's return.
1. **Proposal for `Tree` Type Change:**
   - Jan proposed a modification to the `Tree` type in TreePPL, suggesting the use of branch lengths instead of age for better tree representation.
   - No objections were raised, and Jan will initiate the implementation of this change.
1. **Tree Inference Model:**
   - Emma has been actively working on debugging an issue related to the tree inference model.
   - The problem arises when using more realistic data, specifically longer sequences with gaps.
1. **Mariana's PR:**
   - Discussion and merging of [Mariana's PR](https://github.com/treeppl/treeppl.github.io/pull/10) have taken place.
   - The PR involves adding the *Interfaces to TreePPL* page to TreePPL's website.
1. **Viktor P's PR:**
   - Viktor P's PR is currently in draft status and wasn't discussed further during this meeting.
1. **Upcoming Meeting with Daniel:**
   - A meeting with Daniel is scheduled for Wednesday, January 17, 2024.

# 2024‐01‐15

Participants: Emma, Mariana, Viktor S, Jan, Fredrik, David

Note-Taker: Emma

1. **Status Update:** 
   - Meeting with Daniel on the 17th of Jan, 17-18 CET, focusing on inference strategies and analysis techniques e.g. alignment. The meeting will be recorded. This will probably be followed by a similar meeting with people from Bouchard-Cotes group, they are interested in implementing their algorithms in TreePPL.
   - David shared the news that operator overloading will be included in the release, thanks to Viktor P and Linnea in David's team. It will work for existing operators. 
   - Gizem has implemented Delayed Sampling now, and is working on optimization.
   - Emma's problem mentioned last week is due to memory limitations: the empirical trees cannot be outputted from TreePPL at the moment due to memory requirements when writing the json files. It was decided that subsampling (current issue #47) needs to be included in the release. Sample compression to be looked into further down the line. 
   - Jan's suggestion of replacing age with branch length was discussed. The group decided that a node should have a list of children, which will make both root nodes and polytomies possible. 

1. **PR's:** 
   - None this week. 

1. **Task Review and Discussion:** 
   - No changes to the task list.
   - Emma proposed setting some meetings in anticipation of the submission target date 1 of March. (Still this date?) Potentially a meeting on the manuscript will be scheduled. 

# 2024‐01‐29

Participants:

- @gizemcaylak
- @kudlicka
- @ronquist
- @vsenderov - note taker
- @maribraga
- @vresbok

Decisions and such:

1. @gizemcaylak is now part of the TreePPL team. We have decided to include her in the upcoming paper. She will contribute delayed sampling and can help with the compiler backend and CorePPL (inference). She is also part of the GitHub organization, https://github.com/orgs/treeppl/people. However, we have found out that for some reason Emma (@vresbok) is not part of the GitHub organization. @david-broman, or @ronquist, could you please add her as well?
2. We decided to include the regression https://github.com/treeppl/treeppl/issues/56 in the release milestone.  I have already contributed an urgent fix for that https://github.com/treeppl/treeppl/pull/57.

Discussion:

Fredrik brought up the fact that he would like to have efficient MCMC inference on diversification models in the first release.  This is indeed a very important issue, and we have discussed it previously several times during the verification of AnaDS and with Daniel when we were trying to align CRBD, and when looking at Jeremy's fossilized birth-death model. Since Fredrik has huge expertise in this matter, he can help us understand what is missing from TreePPL to get good MCMC performance on diversification models.  One thing that seems obvious is the addition of _moves_, like a sliding move to the λ parameter, for example.

However, it is unclear to me at the moment if it is just that.  I suspect we need to have a way of caching and not recomputing the hidden trees between the steps, but I could be wrong. I have shared some ideas with Jan already in private, but they are too raw yet. To properly analyze the issue the following items need to be carefully studied:

- Daniel's paper on aligned MCMC https://arxiv.org/pdf/2301.11664.pdf, in particular Section 5.2 (Aligned Lightweight MCMC)
- One of the hand-crafted diversification schemes for MCMC, for example https://github.com/ignacioq/Tapestree.jl/tree/insane

It seems to me that it is impossible to meet the Mar 1 release deadline if any of this is to implemented in it. There is a possibility to go May 1 deadline and submit to a special issue of ACM Transactions of Probabilistic Machine Learning, https://dl.acm.org/pb-assets/static_journal_pages/topml/pdf/TOPML_CfP_SI_Probabilistic_Programming.pdf.

Outstanding tasks:

- [x] add @vresbok to the organization
- [x] merge PR 57

# 2024‐02‐05

Participants:

Mariana, Jan, Viktor S, Viktor P.

Discussion:

We did a short status update for Viktor P and then discussed the host repertoire model and implementing MCMC. We are hopeful that SMC will produce correct inference for the host repertoire model, even if it might be more efficient with rejuvenation (MCMC).
Viktor P will join Mariana, Jan and Fredrik in reviewing the host repertoire model to make sure we are doing propose and repay correctly.

PR's:

We reviewed and approved [PR #57](https://github.com/treeppl/treeppl/pull/57).

To do:

- [x] Add a GitHub action to run tests when a PR is proposed (to avoid that PR's produce compiling errors). Note that this way PRs will be tested independently from each other.

# 2024‐02‐12

No meeting today, Viktor S writes some general notes.  Jan has contributed a syntax highlight extension.  Viktor S has written some Python utilities. Emma should be a member of the org now. There is a draft PR by Viktor S for continuous integration for the TreePPL compiler https://github.com/vsenderov/treeppl/actions/runs/7873947708.

Here is the status of the individual subprojects:

- treepplr - we have an initial release, Mariana will work with Viktor S and Jan to drive forward
- documentation - Emma and Viktor S are working on a review of the outstanding issues
- compiler - 12 open issues; 8 closed; Viktor S is currently working on https://github.com/treeppl/treeppl/issues/51; Viktor P has a draft for https://github.com/treeppl/treeppl/issues/13; Viktor S has a draft for https://github.com/treeppl/treeppl/pull/58
	- There is a big feature request by Fredrik that has not been discussed, see below
- python-utils - ✅ completed, pending discussion
- treeppl-python - ✅ I will let Jan be judge of that, but I count as completed
- alignment discussion - ✅ done
- syntax - ✅ done

So we ought to work on R library, doc, and compiler still + the article.  Also see following big discussion items though:

- [ ] installation pipeline discussion
- [ ] Milestone target in light of MCMC (no more Mar 1?)

And smaller items:

- [ ] If he wants, Jan can present his new VS Code syntax highlighting extension. Viktor S has tested it and likes it.
- [ ] Viktor S would like to present the new `treeppl-utils-python` package
- [ ] A new PR by Viktor S ready to be discussed for `treeppl-python` https://github.com/treeppl/treeppl-python/pull/3

# 2024-08-27

title: TreePPL - Meeting with Jan, Tim, and David to Discuss Python Things
date: 2024-08-27
participants:
  - "[[Jan Kudlicka]]"
  - "[[Tim Virgulay]]"
  - "[[Viktor Senderov]]"
  - "[[David Broman]]"

## Discussion 1

Tim asks how to read a tree into TreePPL?

- Jan explains how `base.py` works (the original version)
- Viktor S thinks we should not try to mimic the OO-structure of the Python package in R, as object-orientation is a bit of an afterthought in R and is confusing (three different OO-systems)
- Jan explains JSON serialization of user-defined types
- Rough sketch of how to do the things in R: use the Python package to generate `input.JSON`.  Then read this into R and devise functions to generate such datastructures.  Try to serialize back after reading from R, and see if the TreePPL program accepts the R JSON output.

Tim says he has validated the drift kernel stuff.  I had some more discussions with him and we will run some additional tests.

## Discussion 2

Additional participants: David

- Anders has packaged Miking and OCaml as a stand-alone using the NIX package manager
- Miking-DPPL will be part of Miking
- There will be a release system for Miking
    - Miking + Miking-DPPL will have a release candidate
    - As soon as this is available, we will test whether TreePPL works with the release candidate
    - If yes, then we will make an official release of Miking and update the releases of TreePPL-Python and TreePPL-R to require this specific Miking version
- TreePPL release system
    - We have the core TreePPL compiler in its own repo, this does not get an official release
    - Have Python TreePPL and R TreePPL, which package the TreePPL compiler as data and those get released
- Perhaps getting rid of the environment variables (only `mi` and `tpplc` should be dependencies)?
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

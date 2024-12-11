# 2023‐11‐27

Note-taker: Viktor S

Meeting notes for 2023-11-27.  Emma, Mariana, Viktor P, Viktor S, Fredrik.  Discussed PR #41, which introduces type annotations on `let` and `assume`.  We like.  This PR alleviates Issue #36 ("Something is wrong with projections"), however does not solve.  Will merge.

# 2023‐12‐04

ViktorP, Fredrik and I (note: Emma) were there today. Brief notes are:

  - ViktorP has a PR on better projections, as shared above. I will for sure test this soon :slightly_smiling_face:
  - I have a PR on the treeppl website, a proposed way of sharing things that are “in development”. I have an example with version 0.1 of the style guide. 
    https://github.com/treeppl/treeppl.github.io/pull/3
  - I have another PR, on treeppl/treeppl that merges the tree inference with pruning and factors (for large trees). 
    https://github.com/treeppl/treeppl/pull/48

We did not review these PR’s in detail today since so few of the group were present.

# 2023‐12‐11

Note-taker: Mariana

PR review: All PRs are approved.

  - Emma [treeppl.io](http://treeppl.io/) - Using Admonitions to warn about pages under construction. Started the style guide.
  - Emma treeppl - Tree inference with prunning. Small change: change states to integers instead of reals.
  - Mariana - Host repertoire model is ready.
  - Viktor P. - Projections

Paper submission and to-do list

  - List of things that need to be done before submission: installation and small examples
  - Discussion point: separate installation of treeppl and python/R packages?

# 2023‐12‐18

0. Who will take notes (Viktor S) Present: David, Emma, Mariana, Viktor P, Viktor S, Fredrik
1. Who is here and people reports: 
    1. Jan and I talked about installation, also Jan is working on Negative Binomial and Geometric distribution
    2. Mariana has been working on R package - coin flipping example there
2. PR - we like https://github.com/treeppl/treeppl/pull/50, the other one Jan has to merge (https://github.com/treeppl/treeppl-python/pull/2)
3. Discussions
    1. Installation - let's decide what to do when Jan comes back, but people argue for `pip install` binary package and the R equivalent.
    2. Reorganization of TODO's -- looked at what goes into First Release. The review is not complete but in the new year, I will do some tags system to mark the issues that we have discussed for the first release, and which should still be discussed, so that we know what is left.
    3. We will approach dlunde for an a discussion of inference efficiency
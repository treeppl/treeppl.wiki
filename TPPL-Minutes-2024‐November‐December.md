# **07/11/2024**

Participant : David, Emma, Gizem, Fredrik, Mariana, Tim, Viktor P.
Note taker : Tim

## Information delivery
 - Have a minute for each meeting on GitHub wiki (Treeppl repo). 1 page per year.
 - Using Slack as a chat for informal discussions and notifications for activity from the repo. 
 - Using GitHub Discussions (Treeppl repo) to have formal discussion.

## Collective decision
 - Treeppl meeting every Thursday at Kista 10h (dependent of availability - see Slack conversation for more details)
 - If a important decision need to be made collectively :
  1. Open a discussion on GitHub at least the Friday before the meeting
  2. Add and discuss proposals before the meeting
  3. Decide during the meeting

## Dedicate remote calculation computer
 - Need to collect more information (Tim, Viktor P.)
 - Open a discussion next Friday (15/11/2054)

## Treeppl installation
 ### Short term
 - Initialization of a continuous dev testing framework (Viktor P.)
 - Treeppl repo will provide :
  1. Latest working version of Treeppl
  2. Latest compatible version (with Treeppl) of Miking/Miking-dppl as a fork from miking repo
 ### Long term 
 - Create package for miking/miking-dppl and TreePPL

(NB : minutes review by the participant)

# **22/11/2024**

Participant : David, Gizem, Fredrik, Tim, Viktor P.
Note taker : Viktor P., Tim

## Update about the last 2 weeks works.
 - Put a Slack weekly todo list in place to following project advances (see Slack conversation for more details).
 - Forks in the treeppl repo now point at the most recent compatible versions of miking and miking-dppl.
 - miking-dppl fork has extra code (drift-kernel implementation). Temporary patch, need to be fix quick.
 - Viktor P. is working on getting TreePPL and Miking/Miking-dppl compatible.

## Continuous integration
 - Miking group will soon deploy 3 different platform (Linux, Mac, Windows) for testing and bench-marking purposes.
 - Give Miking a release number and release branch.

## Involvement of TreePPL team in Miking development
 - Not against if this is not too time consuming.
 - Priority need to be setup right.

## Remote platform calculation
 - We agree to try to have one in the museum as a test for the next year. See this [post](https://github.com/treeppl/treeppl/discussions/77) for more details. 

(NB : minutes review by the participant)

# **05/12/2024**

Participants : David, Gizem, Mariana, Tim, Viktor P., Viktor S.
Note taker : Tim

## Before the end of the year

### Improvement of the documentation
- Add search bar.
- Make finding information in the documentation easier (e.g. add an explanation about the organisation we use).
- Complete the current documentation (use PR, see later point).
- Organise the wiki / explain what the wiki is used for.

### PR request
- Use PRs as the main way to review code and accept updates.
- Have a PR channel in Slack for review requests and a PR channel for urgent requests (if something is broken).
- Maintainer (who will run tests and merge PRs accepted by the group):
1. Viktor S. => TreePPL, 
2. Mariana => treepplr, 
3. Jan => treeppl-python, 
4. Everyone => TreePPL website

## About next year

### Miking future
- Current immutable data tensor will be replaced by immutable structure (will not change the interface).
- David would really like to create a tutorial related to inference algorithm implementation, but due to new work obligations at the division, he cannot promise a deadline. Hence, if someone else would like to volunteer to do it, it would be very welcome.
- Change in the boostraping incoming.
- Miking will have a release cycle/ continuous integration test expected before April.
- Open the black box. No debugger incoming => print statements at the compilation.

### Miking Coreppl :
- Tutorial for the algorithms already implemented.
- Comparison of inference algorithms for phylogenetic models.

### Wishlist

- Viktor P.
1. More robust testing of the code
2. Operator overloading
3. Test the model/algorithm
4. Flaws in the TreePPL language
5. Compilation more slower than expected

- Viktor S.
1. Seamless installation
2. Correction of the bug issues 15, 64
3. Close issues listed in the google doc (link pinned in the paper channel)

- Mariana
1. Efficient inference for the host repertoire model

(NB : minutes review by the participant)

# **12/12/2024**

Participants : Emma, Mariana, Tim, Viktor S.
Note taker : Tim

## Before the end of the year

### Contributor documentation
- Transfer it from the wiki to the website
- Create a special partition outside the [diátaxis](https://diataxis.fr/) approach
- Landing page to orient contributor to the right topic

### Website PR request
- Accepted but need to verify if the search bar is working
- If not pushing a correction to disable it

## About next year

### Development organization for next year
- Algorithm implementation plan
- Repartitions of the task between TreePPL team and Miking team
- A Doodle will be provided to organize a meeting in early January with everybody

### Wishlist

- Emma
1. Efficient inference

No more meetings scheduled this year, merry holidays and happy new year !

(NB : minutes under review by the participants)
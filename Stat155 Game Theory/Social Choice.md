

## Types of voting


### Condorcet Winner
The candidate that wins all pairwise contests is selected as the winner.

### Plurality Voting
The candidate with the most first place rankings is selected as the winner.

### Borda Counting
Assign 3, 2, 1 for each rank, respectively
Mutipy the number of votes but the rank and order by majority

3

## Definitions
- $\Gamma$ the set of candidates.
- $\succ_i$ voter \(i\)’s ranking of the candidates.
- $\pi=(\succ_1,\ldots,\succ_n)$: everyone’s rankings collected together, called a **preference profile**.
- $(f)$: the method used to choose the winner, such as plurality or Borda count.

	Voting Rule
- produces a single winner

Ranking Rule
- A > B B > C => A > B > C (transitive)
- Produces a social ranking

### Independence of Irrelevant Alternatives (IIA)

## Properties for Voting and Ranking Rules
- Anonymity (symmetry): 
	- A voter should not hold more power than another
- Monotonicity
	- If a voter moves a candidate up without changing the other preferences, it should not move that candidate down
- Condorcet Winner Criterion
	- If a candidate beats all others in a pairwise contest, the candidate should be the winner
	- Condorcet Loser Criterion: the candidate that loses to all other candidates pairwise should never be selected to be winner.
- IIA with Preference Strengths
- Cancellation of Ranking Cycles

### Condorcet Paradox
When the social preference is not transitive, therefore forming a cycle.
This happens when each candidate loses at least one pairwise contest, meaning there is no Condorcet winner

	
###  Instant Runoff Voting (IRV)
In a round with m>2 candidates, the candidate with the fewest first place votes is eliminated, then a new round begins amongst the m-1 candidates. 

When m=2 candidates, a majority rule is applied to elect the winner.
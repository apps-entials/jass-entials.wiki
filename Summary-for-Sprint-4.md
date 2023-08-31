# Features added:

## Increased CPU logic
- Now, a continuously augmenting data set is known to the cpu
- Whenever a player's cards that they must (not) hold in their hand, that data set will be updated with the information
- This data set includes
  - Suits not in the hand
  - guaranteed cards
  - number of cards per suit
  - number of aces in the hand
  - number of sixes in the hand

## Sidi Barrani CPU logic
- When betting, the CPU follows betting rules
- When seeing bets, the CPU adapts the known cards data set accordingly
- When playing, the data set is used to improve the tactics of the Montecarlo simulation

## Sidi Barrani Doubling
- Now, both the human player and the cpu's have the chance to double the opponent
- When a player doubles, the game starts witht the trump suit whose bet was doubled
- The CPU bidding logic is used to determine when to double

## Point limit setting
- In the settings, point limits can be set
- When a team reaches that point limit in a game, the game is over and that team wins
  - This can be done for Sidi Barrani and Schieber
![Screenshot_20230831_162007_Jass-entials](https://github.com/apps-entials/jass-entials/assets/71313761/835e03aa-e744-4451-831f-6d54d72397e0)

# Problems:
- Implementing the better CPU logic took much longer than anticipated

# Comments:
- Some testing has been skipped, anticipating future changes in the cpu tactics and due to time constraints
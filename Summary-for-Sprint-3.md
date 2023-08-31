# Features added:
## Schieber bidding cpu logic
- points are assigned to different card combinations
- hand cards are evaluated based on those conditions
- if a certain threshold is met for card combinations they are considered for makeing trump
- the best card combination considering the threshold is selected for trump
- if no combination meets the threshold, the cpu passes
- the threshold disregarded when the cpu must select a trump (i.e., when the cpu is betting backhand)

## Coiffeur bidding interface
- coiffeur biddin is now enabled
- the cpu does not yet bet according to a system (for the moment, it is just random)
- cpu betting logic will be added at a later stage
- when bidding, the player sees the multiplication factor of the trump

![Screenshot_20230831_155814_Jass-entials](https://github.com/apps-entials/jass-entials/assets/71313761/65c9354a-b57b-4168-8054-da273aed5401)

## Round points and Game points displaying:
- at the end of a round, the points per team in the current round and the total points won in the game are displayed
- the round and game points do not yet take multiplication factors into accound
  - such as bidding in Sidi Barrani or trump suits in Coiffeur
# Comments:
Schieber Betting logic most likely still needs some tweeking in the future.
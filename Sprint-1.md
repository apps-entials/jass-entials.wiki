# Features added:
- Login page added with google authentication
  - Can log in via google or as guest 
  - (Both ways, at the moment no email is used)
- Activity added to select game mode
  - Sidi Barahni --> takes you to bidding page of Sidi Barahni
  - Coiffeur --> takes you to empty page
  - Schieber --> takes you to empty page
- Cards
  - French cards are displayed in a fan
- Sidi Barahni bidding
  - Bidding for current player works
  - Other players are CPU and bid a random suit with probability 0.1
- Sidi Barahni playing
  - Can play cards
  - Illegal moves are disabled (can't click the cards)
  - Other players simulated by CPU
    - Play random card of the ones allowed


# Problems:
- Wanted to upgrade to gradle 8 but did not manage due to problems with cirrus ci:
  - Java 17 is needed for gradle 8 but cirrus seems to only have Java 11
- Displaying cards in a fan
  - Some problem with the space on the page forces the cards to be at a different height than expected by the code
  - Moved back for a later sprint

# Comments:
Longer sprint than usual, from now on, 40h planned for every sprint
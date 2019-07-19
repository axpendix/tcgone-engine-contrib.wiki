### Battleground
It holds every aspect of the game and is unique for a game. All effects and cards are tied to this instance and it can be accessible from anywhere by `bg`. 

### [PokemonCardSet](https://github.com/axpendix/tcgone-engine-contrib/blob/master/src/tcgwars/logic/util/PokemonCardSet.java)

This is the in-game Pokemon construct that holds information on card stack, damage, special conditions, abilities and the instance is saved/referenced in direct/delayed effects. Denoted as `pcs` in short.

### [PcsList](https://github.com/axpendix/tcgone-engine-contrib/blob/master/src/tcgwars/logic/util/PcsList.groovy)

A list of `PokemonCardSet` that has convenience methods for selection, etc. 
[`BenchSet`](https://github.com/axpendix/tcgone-engine-contrib/blob/master/src/tcgwars/logic/util/BenchSet.java) is a subclass for player benches.

### [CardList](https://github.com/axpendix/tcgone-engine-contrib/blob/master/src/tcgwars/logic/util/CardList.groovy)

Basically an array of cards, has some convenient methods. 
[`DeckCardList`](https://github.com/axpendix/tcgone-engine-contrib/blob/master/src/tcgwars/logic/util/DeckCardList.groovy) is a subclass for player decks.

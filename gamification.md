Voir aussi [[jeu vidéo]]

## Introduction

Éthique
* https://games.slashdot.org/story/18/08/26/0738230/videogame-developers-are-making-it-harder-to-stop-playing
* Chasing the Whale: Examining the ethics of free-to-play games https://www.gamasutra.com/view/feature/195806/chasing_the_whale_examining_the_.php?print=1

## principes
* http://yukaichou.com/gamification-examples/octalysis-complete-gamification-framework/


## techniques

### open standards
https://openbadges.org/

### google play
https://developers.google.com/games/services/common/concepts/achievements

### facebook games (deprecated)
* https://developers.facebook.com/docs/reference/opengraph#object-type. "game.achievement"
  * This object type represents a specific achievement in a game. An app must be in the 'Games' category in App Dashboard to be able to use this object type. Every achievement has a `game:points` value associate with it. This is not related to the points the user has scored in the game, but is a way for the app to indicate the relative importance and scarcity of different achievements:
    * Each game gets a total of 1,000 points to distribute across its achievements
    * Each game gets a maximum of 1,000 achievements
    * Achievements which are scarcer and have higher point values will receive more distribution in Facebook's social channels. For example, achievements which have point values of less than 10 will get almost no distribution. Apps should aim for between 50-100 achievements consisting of a mix of 50 (difficult), 25 (medium), and 10 (easy) point value achievements

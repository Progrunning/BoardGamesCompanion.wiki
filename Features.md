# Contents
- [Collections](#collections)
  - [Filter](#filter-and-sort)
  - [Search](#search)
- [BGG Integration](#bgg-integration)
  - [Game Details](#details)  
  - [Search](#search)
  - [Sync](#sync-down-collections)
  - [Top 50 Hot Board Games](#top-50-hot-board-games)
- [Log Games](#log-games)
  - [Entering Points](#entering-points)
  - [Statistics](#statistics)
# Collections

Board Games Companion app allows you to keep track of three different type of collections - your **own**, your **friends'** and games that are on your **wishlist**.

<p>
  [[/images/collections.png|width=300px]]
  [[/images/details_collections.png|width=300px]]
</p>

## Filter and Sort

You can **filter** and **sort** your collections by different categories. This feature helps identifying or finding specific games (e.g. a game that can be played with 5 players).

<p>
  [[/images/collections_filters.png|width=300px]]
  [[/images/collections_filtering.png|width=300px]]
</p>

## Search 

Type the title of a board game that you're looking for, in the top search bar, to find it in your collection.

[[/images/collections_search.png|width=300px]]

# BGG Integration

The app integrates with the [Board Game Geek](https://boardgamegeek.com/) via its publicly available [XML API](https://boardgamegeek.com/wiki/page/BGG_XML_API2). It uses this API to 

- Retrieve the [detailed information](#details) about the board games
- [Search](#search-board-games) for any title
- [Sync down BGG collections](#sync-down-collections) 
- Show the currently [TOP 50 hot board games](#top-50-hot-board-games).

## Details

The game details screen consists of the condensed information about the board game, divided into sections. 

On the details screen you can find information about the game statistics, among which are BGG **ranking** and **rating**. In the general section you can see **how many player** can play the game, **how long** it takes on average to finish a game or what is the **complexity of the game**. The page also allows you to view what expansions a game has - when tapped on the app will take you to their respective details pages.

<p>
  [[/images/details.png|width=300px]]
  [[/images/details_expansions.png|width=300px]]
</p>

## Import Collections

If you're a part of the [**B**oard **G**ame **G**eek](https://www.boardgamegeek.com/) community then you could provide your BGG username and import your existing collection into the app.

There are two ways of doing it. If you don't have any games in your collection yet, then you will see the screen with instructions on how to add the games to your collection - you can either search for them or enter your BGG username and import your existing collection. The other option is to go to *settings* bottom tab and from there you can enter your username and hit *sync*.

 Both of the above work in the same way. The app reaches out to BGG XML API and retrieves your collections. The BGG collections are mapped into the BGC app collection in the following way:

 - [BGG] Own -> [BGC] Owned
 - [BGG] Whishlist -> [BGC] Whishlist
 - [BGG] Want To Buy -> [BGC] Whishlist

<p>
  [[/images/sync_games.png|width=300px]]
  [[/images/sync_settings.png|width=300px]]
</p>

> **NOTE:** The app does not provide the ability to sync game collections back to BGG For example, if you add new games to your collection using BGC App and hit sync, these will not show up in your Board Game Geek profile.

## Search Board Games

Browse through the database of virtually all of the board games out there. Type in the full or partial title of the game that you're interested in and hit submit.

[[/images/search.png|width=300px]]

## TOP 50 Hot Board Games

See what are the hottest titles that people are currently expressing interest in. This TOP 50 list is an equivalnet of what you would see on the BGG webiste.

[[/images/hot_board_games.png|width=300px]]

# Log Games

Keep track of your game scores and different type of statistics by logging games.

<p>
  [[/images/logging_a_game.png|width=300px]]
</p>

## Entering Points

BGC provides an intuitive and easy to use expeprience of entering points.

<p>
  [[/images/entering_score.png|width=300px]]
</p>

## Statistics

Gameplays summary screen provides simple insights to the games you played in a form of few statistics. Namely the app shows the following stats:

- Number of played games
- Average player count
- Average playtime
- Highscore
- Average score
- Total playtime
- Top 5 scorers
- Personal
 - Best score
 - Average score
 - Number of played games

<p>
  [[/images/plays_summary_stats.png|width=300px]]
</p>

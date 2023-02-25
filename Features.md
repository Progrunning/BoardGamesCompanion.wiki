# Overview
This page is divided in sections that describe all of the features of the Board Games Companion application.
# Contents
- [Overview](#overview)
- [Contents](#contents)
- [Collections](#collections)
  - [Filter and Sort](#filter-and-sort)
  - [Search: Collections](#search-collections)
- [BGG Integration](#bgg-integration)
  - [Details](#details)
  - [Import Collections](#import-collections)
  - [Import Plays](#import-plays)
  - [Search Board Games](#search-board-games)
  - [TOP 50 Hot Board Games](#top-50-hot-board-games)
- [Log Games](#log-games)
  - [Players](#players)
  - [Entering Points](#entering-points)
  - [Statistics](#statistics)
  - [Settings](#settings)
- [Play History](#play-history)
- [Backup](#backup)
    - [Backup - steps on your current device](#backup---steps-on-your-current-device)
    - [Restore - steps on your new device](#restore---steps-on-your-new-device)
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

## Search: Collections

On the search collections page you can find board games in any of your [collections](#collections). Simply start typing a board game name that you're interested in and the suggestions will automatically start showing up.

[[/images/collection_search_suggestions.png|width=300px]]

After submitting your query or picking one of the suggestions the results, with board game details, will show on the screen.

[[/images/collection_search_results.png|width=300px]]

# BGG Integration

The app integrates with the [Board Game Geek](https://boardgamegeek.com/) via its publicly available [XML API](https://boardgamegeek.com/wiki/page/BGG_XML_API2). It uses this API to 

- Retrieve the [detailed information](#details) about the board games
- [Search](#search-board-games) for any title
- [Import BGG collections](#import-collections) 
- Show the currently [TOP 50 hot board games](#top-50-hot-board-games).

> NOTE: **Syncing collections and plays back to BGG is not possible**. There is no officialy exposed APIs to authenticate users, which is required for syncing. Every other app that does allow users to sign in with BGG is essentially "hacking" (for the lack of a better word) their way through the existing system. This process is not officially supported and can break at any moment. Additionally, it's doesn't adhere to the best practices and recommendations in terms of security (i.e. handling the sign in process and user's credentials). The fragility of the process mentioned above and the fact that the sign in process wouldn't be transparent and considered secure - you would need to trust the app you provide credentials to, that it won't do anything malicious with them - we have decided not to follow that path. Rest assured, that if/when BGG decides to create an official and secure way of signing users in we will definitely jump on that bandwagon.

## Details

The game details screen consists of the condensed information about the board game, divided into sections. 

On the details screen you can find information about the game statistics, among which are BGG **ranking** and **rating**. In the general section you can see **how many player** can play the game, **how long** it takes on average to finish a game or what is the **complexity of the game**. The page also allows you to view what expansions a game has - when tapped on the app will take you to their respective details pages.

<p>
  [[/images/details.png|width=300px]]
  [[/images/details_expansions.png|width=300px]]
</p>

## Import Collections

If you're a part of the [**B**oard **G**ame **G**eek](https://www.boardgamegeek.com/) community then you could provide your BGG username and import your existing collection into the app.

There are two ways of doing it. If you don't have any games in your collection yet, then you will see the screen with instructions on how to add the games to your collection - you can either search for them or enter your BGG username and import your existing collection. The other option is to go to *settings* bottom tab and from there you can enter your username and hit *import*.

 Both of the above work in the same way. The app reaches out to BGG XML API and retrieves your collections. The BGG collections are mapped into the BGC app collection in the following way:

 - [BGG] Own -> [BGC] Owned
 - [BGG] Whishlist -> [BGC] Whishlist
 - [BGG] Want To Buy -> [BGC] Whishlist

<p>
  [[/images/sync_games.png|width=300px]]
  [[/images/sync_settings.png|width=300px]]
</p>

> **NOTE:** The app does not provide the ability to sync game collections back to BGG.

## Import Plays

If you have logged games in your BGG profile you can now import them over to BGC. Importing of plays can be done by tapping on the import action button on the game statistics page (top right corner). Once the import is done, the plays should show up in the history tab and the statistics for that game should automatically update. 

Importing plays from BGG will also automatically create new players, if they don't yet exists. Existance of a particular player will be determined by their name - must be an exact match.

There could be situations when a play failed to import or cannot be imported. The failures will be listed under the *Import errors* section in the import report dialog with a short explanation of the problem encountered. The report will be generated after the import has been completed. You will have the ability to email us the report with errors - we will look into and assess these to see if there are any unexpected problems.

<p>
  [[/images/import_plays_button.png|width=300px]]
  [[/images/import_loading_indicator.png|width=300px]]
  [[/images/import_report.png|width=300px]]
</p>

> **NOTE:** There's no global way of importing all of the logged games from BGG.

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

## Players

To start loging scores of your plays you need to create players. Add all of your family members and/or friends that you enjoy a game with.

You will need to provide player's **name**. Optionally you can take a photo of a player or pick an image/photo from your phone's gallery.

<p>
  [[/images/no_players.png|width=300px]]
  [[/images/create_player.png|width=300px]]
  [[/images/update_player.png|width=300px]]
  [[/images/players.png|width=300px]]
</p>

## Entering Points

BGC provides an intuitive and easy to use experience of entering points.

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

## Settings

In game settings you can change the winning condition of your game. Currently the app supports only two winning conditions, namely:

- Highest score 
- Lowest score

<p>
  [[/images/game_settings.png|width=300px]]
</p>

# Play History

The play history bottom tab let's you view the history of your logged games. The list of tiles with game summary are ordered by the date.

<p>
  [[/images/play_history.png|width=300px]]
</p>


# Backup

If you don't want to lose your game collections, game plays, scores and your players then before switching to a new device please make sure to create a backup of your data. Follow the below steps to successfully backup and restore BGC app data:

### Backup - steps on your current device

1. Go to the Settings page using hamburger menu in the top-left corner of the screen
2. Tap on the backup button to create a backup
 - You can create as many backups as you like
3. A new list entry, with the current time stamp, in the backup and restore section should appear
4. Tap on the share icon of the item
5. Pick a way of sharing/saving the backup file that will allow you to restore it on your new device - think of this as a storage place for your data that you will be able to access from the new device. This would usually be some sort of a cloud drive (e.g. Google Drive or iCloud)

The below are screenshots of the screens mentioned in the above steps.

<p>
  [[/images/backup_settings_hamburger_menu.png|width=300px]]
  [[/images/backup_settings_page.png|width=300px]]
  [[/images/backup_settings_page_share.png|width=300px]]
  [[/images/backup_settings_page_delete_backup.png|width=300px]]
</p>

> IMPORTANT: 
> - DO NOT delete the BGC app from your old device before successfully restoring it on your new device.
> - The backed up data stays securily on your device and is not used by us in any way.

### Restore - steps on your new device

1. Go to the Settings page using hamburger menu in the top-left corner of the screen
2. Tap on the restore button
 - After performing this step your device might ask you to allow access to your files. Please allow it.
3. Pick the previously backed up data file, that you saved/shared when backing up the data
 - This is when the cloud drive (e.g. Google Drive) comes in handy because it can be accessed from any device

The below are screenshots of the screens mentioned in the above steps.

<p>
  [[/images/backup_settings_page_restore.png|width=300px]]  
</p>

> NOTE: The backup file is platform independed, meaning that there's no problem of using the backup on Android or on iOS, even if it was generated on a different platform.

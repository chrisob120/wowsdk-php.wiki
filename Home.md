# PHP SDK for Blizzard's WoW API
[![experimental](http://badges.github.io/stability-badges/dist/experimental.svg)](http://github.com/badges/stability-badges)

PHP WoW SDK is an SDK to interact the World of Warcraft API.

**Note:** This library utilizes [GuzzlePHP](http://guzzle.readthedocs.org/) 

## Main Features

* Services work with all applicable APIs (https://dev.battle.net/io-docs)
    * Achievement
    * Auction
    * Boss
    * Challenge Mode
    * Character Profile
    * Guild Profile
    * Item
    * Mount
    * Pet
    * PVP
    * Quest
    * Realm Status
    * Recipe
    * Resources
    * Spell
    * Zone
* Supports Blizzard's OAuth 2 authentication process to access user profile information
* Utilizes GuzzlePHP's LastModified header option with caching to decrease HTTP requests
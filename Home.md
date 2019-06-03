# Welcome to the LOLStatsWeb wiki!

In this project we are using using [REST API from Riot games](https://developer.riotgames.com) for displaying game statistics such as match history, info about players, ...

Project is utilizing XML database for storing already searched requests. Schema for this database can be found [here](https://github.com/chocholacek/LOLStatsWeb/blob/master/App/schema.xsd). If no data for certain player are present in database, API will be called and simple info such as summoner name and level is stored in the database.
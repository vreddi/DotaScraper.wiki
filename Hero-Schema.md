# Hero Schema
|    Property   | Type                | Description                                                                                                                    |
|:-------------:|---------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Name          | String              | Name of the hero.                                                                                                              |
| LocalizedName | String              | ID form of hero name that is used to uniquely identify a hero.                                                                 |
| Roles         | String[]            | A list of both the official and unofficial roles. <br><a target="_blank" href="https://dota2.gamepedia.com/Role">More info</a> |
| Popularity    | Integer             | Based on how many times the hero is picked in games, the popularity rank is determined.                                        |
| WinRate       | Float               | Percentage of games that are won by the team picking a certain hero.                                                           |
| LanePresence  | <a href="https://github.com/vreddi/DotaScraper/wiki/LanePresenceStats">LanePresenceStats</a>[] | Based on the lanes the hero is played in, this property packs a bunch of stats about the hero per lane.                        |
| Description   | String              | TBD                                                                                                                            |
| Lore          | String              | TBD                                                                                                                            |
| Image         | String              | Link of the hero image.                                                                                                        |
| SourceLink    | String              | <a target="_blank" href="https://dotabuff.com">Dotabuff</a> link of the hero's page                                                                                               |
# Character Stats Reference
Descriptions and defaults of public variables in the character class.

| Stat                         | Description                                                                                                                                                 | Default                               |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| Primary/<br>Secondary Weapon | Object references to this character's weapons<br>Not necessary for EnemyTest objects.                                                                       | -                                     |
| Movement Speed               | Character's max speed                                                                                                                                       | 8                                     |
| Acceleration                 | How fast character reaches max speed                                                                                                                        | 20                                    |
| Health                       | Character's starting health                                                                                                                                 | 100                                   |
| Max Health                   | Character's maximum health                                                                                                                                  | 100                                   |
| Local Time Scale             | How fast time moves for this character. Only serializable for viewing purposes, do not modify                                                               | 1                                     |
| Affects Global Time          | Whether this character pauses the entire game when it gets hit or lands a hit<br>If false, only pauses itself                                               | TRUE for players<br>FALSE for enemies |
| Team                         | Character's team. Characters on same team cannot damage each other<br>Possible team names are: Red, Blue, Yellow, Green, Orange, Purple, Cyan, Black, White | Blue for players<br>Red for enemies   |
| Count Towards Team Total     | Whether this character is required to be defeated to win                                                                                                    | TRUE                                  |
| Dash Cooldown                | (Player only) amount of time to recover TWO dashes. Recovering one dash takes this amount / 2                                                               | 1.2                                   |


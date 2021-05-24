# Games table

## Game Number

Game number should be unique within a week, and **MUST** be sequential, i.e. 1, 2, 3, 4, etc.  This is because we are using GameNumber to calculate number of points for a week (total points and possible points).  If they are left non-sequential, then the total/possible number of points per user will be incorrect.

Additionally, the GameID is meant to be `Week * 100 + GameNumber`, or `1 * 100 + 1 = 101` for week 1 game 1.  As far as I know, this is not a requirement but might be good to keep in case we need to reference GameID instead of GameNumber or something.

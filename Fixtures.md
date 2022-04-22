# Fixtures

This feature requires Live Editor v22.1.1.5 or newer

Feature is available only in career mode.

To load fixtures editor simply find the team in teams editor and the click on "Fixtures" on the list on the right side (as on the screen below)

![](https://i.imgur.com/kVWjlXD.png)

# Favourite and Disliked Teams

![](https://i.imgur.com/omM0X4A.png)

People who used my career mode cheat table for FIFA 20 or FIFA 21 should remember match-fixing and favourite teams feature. Now it's also available in the Live Editor :)

**WORKS ONLY FOR QUICK SIMMED GAMES!**

Basically it allows you to define which team should win or lose their games.

Favourite teams will win all their quicksimed games by 3:0.
If favourite teams will face each other then the team with higher priority level will win. If priority levels also equals then the home team (team on the left side to be more precise) will win.

Disliked teams will lose all their quicksimed games by 0:3.
If disliked teams will face each other then the team with higher priority level will lose. If priority levels also equals then the away team (team on the left side to be more precise) will lose.


# Rescheduling games

The match date here is stored in format YYYYMMDD, so, for example number 20260809 means
9th October 2026. You can change the number to change the date of the match. Doing this may lead to undefined behavior  including game crashes or even completely breaking your career save, so overall it's not recommended.

If you decide to take the risk then try to avoid situations like:

    * Reschedule only club league games (stay away from all kind of cups or international games)
    * Avoid situations where one of the clubs will have multiple games scheduled on an single day
    * Reschedules the games as early as possible.
    * Don't reschedule the games at match day. Especially the game that you have to play today.
    * Don't set dates in the past, lol

That's the most obvious things that comes to my mind that can be dangerous.


# Other Leagues Fixtures

For the games that your team can't participate the game does the minimal simulation, for example you manage team in EPL, so the game will do minimal sim for games in LaLiga or Budesliga. I'm not sure how that exactly works, but the tool won't show you these fixtures. Also, seems like the game do the simulation every time you open league table in-game for other leagues, so you can use this behavior to completely restructure league tables with "Favourite and Disliked Teams" even at the end of the season (but probably [Standings Editor](https://github.com/xAranaktu/FIFA-22-Live-Editor/wiki/Standings) will be still easier to apply ;p)

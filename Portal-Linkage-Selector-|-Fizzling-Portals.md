When you use the Portal Linkage Selector you can come to an issue, that when the player passes through a fizzler, only one pair of portals will fizzle.
That's due to the fact, that the linkage id is changed. Here is how you can fix this issue.

When a player is passing for example through a corridor make two fizzlers and two trigger once. Then place somewhere two Portal Linkage Selectors. Like this:
![](https://i.imgur.com/lzuc20P.png)

Connect the two triggers to the two Portal Linkage Selectors. Select the left linkage selector and set it's value to 1. Then select the second linkage selector and set the value, you set when using Portal Linkage Selector in your chamber (E.g. 2). Order doesn't matter, exept the linkage selector set to 1 - it should be last. It should look like this:
![](https://i.imgur.com/666dGa0.png)

Now it should work and fizzle the portals correctly. When the player passes the fizzlers the corresponding Portal Linkage Selectors will fire and then fizzlers will fizzle player's portals.
![](https://i.imgur.com/roHcuFc.png)
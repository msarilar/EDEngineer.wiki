## The basics

Elite Dangerous outputs "event" logs. There is no way to get the current state of your cargo. So for example, you'll get things like:

* Got Shield Pattern Analysis
* Discarded CNN Composites
* Crafted a blueprint that required 1 * HN Mount, 1 * Arsenic
* etc...

These logs were only recently introduced in the game though, so any action you took in the past *cannot* be retrieved. 

## A practical example

So let's say you bought 20 Nanobreakers before the logs were introduced. After they were activated, you sold these 20 Nanobreakers, therefore you would end up with one log:

* Sold 20 Nanobreakers

The application will interpret that as "remove 20 Nanobreakers from cargo". But it doesn't have the log for when you bought them! So you end up with -20 Nanobreakers after a fresh install. 

You will have to override this value (it will generate a "magic" log for that operation and save it for when you start the application later). Do that for every other commodities, materials and data and you're set.

After that, the software will listen to logs outputted by the game and apply these event logs to the state of your cargo in the context of the application. Since you just fixed your initial state in EDEngineer, it will be synchronized with the state in the game.

## Further technical reading

That technique of logging events with a state being an aggregated projection of these events is called Event Sourcing. It's a design that has tons of advantages but comes with some slight inconveniences (especially if it's introduced midway in your product lifecycle). You can find more about it on the internet, I recommend Jérémie Chassaing [coding's blog](http://thinkbeforecoding.com/)!
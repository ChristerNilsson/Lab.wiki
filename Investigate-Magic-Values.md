Example: [Clock](https://svelte.dev/examples#clock)

* To find out the inner workings of a program, change **every** [*magic value*](https://en.wikipedia.org/wiki/Magic_number_(programming)) you can find. 
  * E.g. **numbers** and **colors**. 
* This way you will get a feeling for how the program, eh, ticks. 
* The clock example has about 42 different *magic values* to change. 
  * Try them all, but only one at a time!
* Examples: `1000` `100%` `#333` `0.5` `180` `0` `3` `50` `48` `35` `45` `6` `10`
  * Try **doubling** or **halving** the values. Make a **visible** difference!
  * Try to **guess** the result **before** changing a *magic value*.
  * Colors can be coded using `0123456789abcdef`. Black=`#000` White=`#fff`
    * `01234567` Add 8
    * `89abcdef` Subtract 8
    * `white` may be changed to `yellow`
  * Undo your changes with **ctrl-z**

Some modification suggestions:
* Use `range` where applicable
* Make the minute hand *jump* every minute. Remove the smoothness.
* Make the second hand move *smooth*. No jumps.
* Add a [Swiss Railway]((https://images.app.goo.gl/NqbZRZteReAN6SrQ7)) red circle on the second hand.
* Show the time for New York (-6), Stockholm and Tokyo (+8).
* Make the clock black in the night.
* Make a mirror clock. Moving counter-clock-wise.

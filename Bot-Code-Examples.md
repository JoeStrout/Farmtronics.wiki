You can extend the `bot` module by simply assigning new functions to it.  If you do this in `/usr/startup.ms`, then they will automatically be loaded when any bot (or the Home Computer) is booted up.

### Example: bot.till

This adds a `.till` method that selects the Hoe and applies it to the tile in front of the bot.  (Of course the bot must actually have a Hoe in its inventory for this to work.)
```
bot.till = function
	bot.select "Hoe"
	bot.useTool
end function
```

### Example: bot.water

Similar to the above example, but instead uses the watering can to water whatever is in front of the bot.
```
bot.water = function
	bot.select "Watering Can"
	bot.useTool
end function
```

### Example: bot.plant

This example selects a seed packet by name.  Again, the bot must of course have such a seed packet.  You would call this, for example, as `bot.plant "Parsnip"`
```
bot.plant = function(seedName)
	bot.select seedName
	bot.placeItem
end function
```

### Example: bot.clearGrid

Here's a more complex example that takes two parameters, the width and height of an area to clear, and then moves the bot back and forth, clearing that area.  This involves two right turns at the end of the even rows, and two left turns at the of the odd rows, in order to keep the bot advancing down the rows.
```
bot.clearGrid = function(width, height)
	for h in range(0, height-1)
		bot.clearAndMove width
		if h % 2 then
			bot.right; bot.clearAndMove; bot.right
		else
			bot.left; bot.clearAndMove; bot.left
		end if
	end for
end function
```

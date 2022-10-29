# Side Window
## Window
How to create
```lua
--cheeseUtils.new_side_window(header_text, pos, rect_color, rect_width, text_spacing, text_padding, text_color)
local my_window = cheeseUtils.new_side_window("header", v2(-0.1, -0.1), 0xAA000000, 0.2, 0.05, 0.01, 0xEAFFFFFF)
```

### Methods:
```lua
-- draw
my_window:draw()

-- update - runs the update function of each field
my_window:update()

-- add_field - adds a field
local my_field = my_window:add_field("left", "right", 2) -- position is optional

-- remove_field - removes a field
my_window:remove_field(my_field)

-- update_screen_res - gets screen width and height and stores them (used by text scaling)
my_window:update_screen_res()

-- set_position - takes x and y floats, if nil it will not set
my_window:set_position(nil, 0.35)

-- get_field_by_name - gets field by the left side text
local my_field2 = my_window:get_field_by_name("left")

-- set_text_padding
my_window:set_text_padding(0.008)

-- set_text_spacing
my_window:set_text_spacing(0.06)

-- set_rect_width
my_window:set_rect_width(0.21)

-- set_rect_color
my_window:set_rect_color(0xAA0000AA)

-- set_text_color
my_window:set_text_color(0xFFAA0000)

-- set_header_text - if set to "" it will disable the header text
my_window:set_header_text("cheese")
```

## Field
Made by doing
```lua
local my_field = my_window:add_field("left", "right")
```
### Methods:
```lua
-- set_value
my_field:set_value("right side")

-- set_name - updates the name, make sure to use this as it updates the name for 'get_field_by_name'
my_field:set_name("left side")

-- set_update_function - the update callback, should return at least the value 'return value, name'
my_field:set_update_function(function(field)
   return tonumber(field.value) + 1, tonumber(field.name) - 1
end)

-- update - unlike the window update method this updates the field alone
my_field:update()
```

## Example script
```lua
local cheeseUtils = require("CheeseUtilities")

local window_test = cheeseUtils.new_side_window("test_header", v2(0.5, 0.5))

local firstField = window_test:add_field("left", "right")

do
	local timer = utils.time_ms() + 100
	window_test:add_field("idk", "1"):set_update_function(function(field)
		if timer < utils.time_ms() then
			timer = utils.time_ms() + 100
			local fieldValue = tonumber(field.value)
			fieldValue = fieldValue + 1
			if fieldValue > 25 then
				fieldValue = 1
			end
			return fieldValue, fieldValue > 10 and "> 10" or "< 10"
		end
	end)
end

window_test:set_position(nil, 0.2)

window_test:set_rect_color(0xAA000000)

menu.create_thread(function()
	while true do
		window_test:update()
		window_test:draw()
		system.wait(0)
	end
end)

menu.add_feature("hide cheese", "toggle", 0, function(f)
	if f.on then
		window_test:remove_field(window_test:get_field_by_name("cheese"))
		firstField:set_value("right")
	else
		window_test:add_field("cheese", "menu", 2)
		firstField:set_value("cheese enabled")
	end
end).on = true
```
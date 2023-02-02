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

# Sliders
```lua
--[[
	values (x, y):
		top right is 1, 1
		bottom right is 1, 0
		top left is 0, 1
		bottom left is 0, 0
]]

--[[
	creates a horizontal_slider in the middle of the screen,
	with a hitbox a bit bigger than the drawing size,
	with a default value of 0.5 ie half
]]
local x_slider = cheeseUtils.mouse.horizontal_slider(
	v2(),
	v2(0.1, 0.05),
	v2(0.095, 0.045),
	0.5
)

x_slider:set_pos(v2(0.1, 0.1))

--[[
	this is the default draw function,
	all sliders have it so no need to use this unless you want a custom function.
]]
x_slider:set_draw_function(function(slider)
	--[[
		slider.v2r is a function than modifies the value of a v2 object and returns it,
		do not store in a variable.

		it has multiple v2 objects (4 in this case)
		so calling it multiple times for a function's args is fine

		its better to use this than making a new v2 every frame.
	]]
	scriptdraw.draw_rect(
		slider.pos,
		slider.v2r(
			slider.size.x + default_draw_outline.x,
			slider.size.y + default_draw_outline.y
		),
		0xFFDDDDDD
	)
	scriptdraw.draw_rect(
		slider.pos,
		slider.size,
		0xFF555555
	)

	local is_one_dimensional = slider.type ~= 3
	local is_horizontal = slider.type & 1 ~= 0

	local circle_size =
	(is_one_dimensional and (is_horizontal and slider.size.y or slider.size.x) or 5)

	circle_size =
	is_horizontal and scriptdraw.size_rel_to_pixel_y(circle_size) or scriptdraw.size_rel_to_pixel_x(circle_size)

	--[[
		get_screen_pos returns the screen coords of the slider value,
		if its horizontal or vertical then it'll return a static coord ie `x` will be static in a vertical slider
		in the case of xy sliders both values will change
	]]
	local x, y = slider:get_screen_pos()
	scriptdraw.draw_circle(slider.v2r(x, y), scriptdraw.size_pixel_to_rel_y(circle_size + 2), 0xFFDDDDDD)
	scriptdraw.draw_circle(slider.v2r(x, y), scriptdraw.size_pixel_to_rel_y(circle_size), 0xFF555555)
end)

--[[
	update will only return a value on change
	if you need to get the current value use get_value
]]
local x_value = x_slider:update()

 -- returns value regardless if it changed or not
x_value = x_slider:get_value()

-- returns true or false depending if the mouse is within hitbox
local within_hitbox = x_slider:is_within_hitbox()

--[[
	this is true when the slider is activated
	ie the user clicked on it and is still holding left click
]]
x_slider.within_hitbox

--[[
	types:
		1 - horizontal
		2 - vertical
		3 - xy - like color picker
]]
x_slider.type
```

# Buttons
soon:tm:
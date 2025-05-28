### Print out all vanilla train stops with the specified name that have a train limit other than 1

Replace "depot" with whatever name you want to check. This command is useful if you are worried that some of your depots are configured incorrectly.

`/c local name = "depot"; for _, surface in pairs(game.surfaces) do for _, stop in pairs(surface.find_entities_filtered({name = "train-stop"})) do if stop.backer_name == name and stop.trains_limit ~= 1 then game.print(stop) end end end`

### List all SSPP stations that are currently disabled

This command may be useful if you are worried that you disabled some stations and forgot to re-enable them.

`/c for _, surface in pairs(game.surfaces) do for _, stop in pairs(surface.find_entities_filtered({name = "sspp-stop"})) do if bit32.btest(stop.get_or_create_control_behavior().logistic_condition.constant or 0, 2) then game.print(stop) end end end`
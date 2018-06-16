## Important Types
| Path                      | Description                                                                         |
|---------------------------|-------------------------------------------------------------------------------------|
| /obj/item                 | Anything you can pick up and hold.                                                  |
| /obj/structure            | Inert structures in the world, like girders and machine frames and crates/lockers.  |
| /obj/machinery            | Machines in the world, such as computers, pipes, and airlocks.                      |
| /mob/living/carbon/human  | Humans, Plasmamen, Lizards... Any humanoid (non-Xeno) mob.                          |
| /mob/living/simple_animal | Simple, (mostly) AI controlled critters. Pets, bots, and drones are included here.  |
| /turf                     | Any floor or wall. What makes up the station.                                       |

## Important Helpers
| Proc Name/Signature                                                         | Used to...                                                                                                                                                                                               |
|-----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| get_turf(atom/A)                                                            | ...get the turf that `A` resides in, regardless of any containers. Used in favor of `src.loc` or `loc`.                                                                                                  |
| get_area(atom/A)                                                            | ...get the ultimate area of atom `A`, similarly to `get_turf`. Used instead of `loc.loc`.                                                                                                                |
| get_line(turf/A,turf/B)                                                     | ...get a list of turfs from `A` to `B`.                                                                                                                                                                  |
| pick_n_take(list/L)                                                         | ...`pick()` a list item and remove it from the list.                                                                                                                                                     |
| do_after(mob/user, delay)                                                   | ...check that `user` does not move, change hands, get stunned, etc for `delay`.                                                                                                                          |
| attackedby(obj/item/I, mob/user, click_parameters)                          | ...something is attacked with item `I`.                                                                                                                                                                  |
| isX(mob/M)                                                                  | ...check if `mob` is `X`. Helpers include `iscarbon`, `ishuman`, `isrobot`, etc. See [is_helpers.dm](https://github.com/tgstation/-tg-station/blob/master/code/__DEFINES/is_helpers.dm) for a full list. |

### `/obj/item`
| Variable Name  | Description                                                                                           |
|----------------|-------------------------------------------------------------------------------------------------------|
| name           | The name that appears in the world (and on mouseover if no description is defined).                   |
| desc           | Flavor text which appears on mouseover and on examine.                                                |
| icon           | The icon file to use for the map/inventory appearance of an atom.                                     |
| icon_state     | The icon state name to be used (if the `icon` file has multiple).                                     |
| lefthand_file  | The icon file to use for the in-hand apperance (defaults to 'icons/mob/inhands/items_lefthand.dmi').  |
| righthand_file | The icon file to use for the in-hand apperance (defaults to 'icons/mob/inhands/items_righthand.dmi'). |
| item_state     | The icon state to be used for both the left and right hand in-hand icon files.                        |

| Proc Name/Signature                                                         | Called when...                                                                                        |
|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| Initialize(mapload,...)                                                     | ...item is created.  
| pickup(mob/living/user)                                                     | ...a mob picks up an item.                                                                            |
| dropped(mob/living/user)                                                    | ...a mob drops an item.                                                                               |
| equipped(mob/living/user, slot)                                             | ...a mob equips an item to an inventory slot (note that hands count as slots).                        |
| attack_self(mob/living/user)                                                | ...a mob activates an item/clicks on it in their inventory.                                           |
| attack_hand(mob/living/user)                                                | ...a mob clicks something with an empty hand.                                                         |
| attackedby(obj/item/I, mob/user, click_parameters)                          | ...something is attacked with item `I`.                                                               |
| attack(atom/target, mob/living/user, def_zone)                              | ...`src` is used to attack (click on while holding) `target`.                                         |
| afterattack(atom/target, mob/living/user, proximity_flag, click_parameters) | ...`target` is attacked with `src`. `proximity_flag` is `TRUE` when the user is adjacent to `target`. |

### `/mob/living`
| Proc Name/Signature                                           | Used to...                                                                                                                                                                                                                   |
|---------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| adjustXLoss(amount)                                           | ...damage a mob with damage type `X`, where `X` is one of `Brute`, `Fire`, `Tox`, `Oxy`, `Brain`, and `Stamina`. For example, `adjustOxyLoss(20)` deals 20 oxy damage, while `adjustBruteLoss(-100)` heals 100 brute damage. |
| visible_message(other_message, self_message, audible_message) | ...show `other_message` to viewers, `self_message` to the mob (`src`), and `audible_message` to hearers not in range.                                                                                                           |
| audible_message(other_message, self_message)                  | ...show `other_message` to hearers, and `self_message` to the mob (`src`).                                                                                                                                                      |

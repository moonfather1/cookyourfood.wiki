### customization

the mod uses contents of the file **cookyourfood-potion-effects.json** to determine what effects will be applied to raw food aficionados. the file is in the main config directory and will be recreated if you delete it.

if you just want to change duration values, forget about this and open common config file. set the duration to 0.5 or 2.0 and everything be affected.

### structure

the file contains three objects, each representing a food rank configuration:
```
{
  "light": { something },
  "normal": { something },
  "severe": { something }
}
```
ranks are explained on previous page.

let's go deeper, author knows that the file is not super easy to work with...
```
{
  "light": { similar to below },
  "normal": {
    "effects": [
      {
        "list": [ something ],
        "weight": 10
      },
      {
        "list": [ something ],
        "weight": 15
      },
      {
        "list": [ something ],
        "weight": 35
      },
      {
        "list": [ something ],
        "weight": 25
      },
      {
        "list": [ something ],
        "weight": 14
      }
    ]
  },
  "severe": { similar to above }
}
```
so, let's say the player eats a piece of raw mutton. there is 10% chance that a first list of effects will be applied to them, 15% for second list, 35% for third list, 25% for fourth, 14% for fifth. that's 99 in total giving us another 1% chance to just resist.

weights are capped at 100. if you want players resisting, just make a sum less than 100.

can we go deeper?, let's go one more level...
```
{
  "light": { similar to below },
  "normal": {
    "effects": [
      {
        "list": [
          {
            "effect_id": "minecraft:poison",
            "duration_in_sec": 6,
            "effect_level": 0
          },
          {
            "effect_id": "minecraft:weakness",
            "duration_in_sec": 40,
            "effect_level": 1
          },
          {
            "effect_id": "minecraft:hunger",
            "duration_in_sec": 10,
            "effect_level": 0
          }
        ],
        "weight": 10
      },
      {
        "list": [ list of effects like above ],
        "weight": 15
      },
      {
        "list": [ list of effects like above ],
        "weight": 35
      },
      {
        "list": [ list of effects like above ],
        "weight": 25
      },
      {
        "list": [ list of effects like above ],
        "weight": 14
      }
    ]
  },
  "severe": { similar to above }
}
```
this time we're looking at the first list of effects for normal severity rank.
if the player ends up getting this list (chance is 10%, as we have already established), they get 6 seconds of Poison I, 40 seconds of Weakness II and 10 seconds of Hunger. all of those at once.

that's about the file structure. enjoy.

### mod-added effects

they're allowed in this file, of course.
if you make a mistake and an effect can't be found, a default effect will be substituted (likely slowness, at least for light and normal rank).

Back: [how the mod works](https://github.com/moonfather1/cookyourfood/wiki/How-the-mod-works).
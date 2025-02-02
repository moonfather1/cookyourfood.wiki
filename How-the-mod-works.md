### introduction

this mod adds simple but functional food poisoning to minecraft. not lethal, but 60 seconds of slowness and mining fatigue will motivate players to cook that mutton next time.

### food ranks

food is divided into categories. 
categories are controlled by item tags in this mod's namespace. for example, author has placed apples into `data\cookyourfood\tags\items\ok_to_eat_raw.json` file, ensuring they are always okay to eat. there are 4 files in that directory.

apples and carrots are in ***ok-to-eat-raw*** category. even if some other mod adds baked apple, you can still eat raw ones.

potatoes (raw ones) are in ***light*** category. expect light and brief effects here like slowness.

raw meat is usually in ***normal*** category. this part is important: this category will automatically include all food that can be cooked. so, for example, if a mod adds raw crocodile meat and cooked crocodile meat, raw one will be in this category. modders and modpack makers can add raw crocodile meat (from previous example) into another category using item tags. autodetection has lower priority than tags.

zombie flesh is in ***severe*** category. expect poison, blindness, etc., often more than one effect. food in this category should make your situation worse, not better.

things like pumpkin pie (not cookable and not in any of the 4 tags above) is not affected by this mod.

### gameplay

when the player eats raw food, a set of effects is chosen and applied to the player, for example 60s of weakness plus 10s of hunger.

those effects are read from a json file in config directory; that file can be altered by players (or server owners in multiplayer situation); see the next page for structure.

### caching

picked effects are remembered temporarily.

for example you eat a raw mutton, first time in this play session. a set of effects is randomly chosen and you get 60s of slowness, 60s of weakness and 15s of hunger (for example). now you eat another piece. this time, we don't randomly choose another set (which would likely be other effects). we just increase time of existing effects. for the next 30 minutes, raw mutton gives you that set of effects every time.


Next: [how to customize effects](https://github.com/moonfather1/cookyourfood/wiki/How-to-customize-effects)...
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

### technicalities


Next: [how to customize effects](https://github.com/moonfather1/cookyourfood/wiki/How-to-customize-effects)...
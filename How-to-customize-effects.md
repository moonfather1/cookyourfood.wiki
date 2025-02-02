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

Back: [how the mod works](https://github.com/moonfather1/cookyourfood/wiki/How-the-mod-works).
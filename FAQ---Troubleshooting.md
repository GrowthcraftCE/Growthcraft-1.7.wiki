# Growthcraft Troubleshoot Guide / FAQ
So, Growthcraft isn't working correctly for you?
This guide here will help you with some frequent problems that arise.

## IllegalStateException
`com.google.gson.JsonSyntaxException: java.lang.IllegalStateException: Expected BEGIN_OBJECT but was BEGIN_ARRAY at line 1 column 2`
Remove your `config/growthcraft/**/*.json` config files, (this means from all .json files under the growthcraft config directory)

## NoSuchMethodErrors
`java.lang.NoSuchMethodError: net.minecraft.item.ItemStack.getItem()Lnet/minecraft/item/Item;`

Question, are you using the individual jars?
If your answer is YES, remove the API jar. It's already included in the core.
If your answer is NO, try running your setup with Growthcraft ALONE. If the problem persists, don't be afraid to report it!

## Brew Time, Brew Yield etc... aren't changing after changing settings in the growthcraft/*.cfg

This issue is present in 2.4.x, with the introduction of the User API: Brewing, Fermenting, Pressing recipes are generated when you start minecraft and their are no config files present, the initial values are pulled from the basic config (growthcarft/cellar.cfg), if you change the brew time, or brew yield, its best to:
* A - Remove the generated JSON config files
* B - Edit the JSON config files

Note that the config options will be REMOVED in 2.5.x in favour of using the JSON API instead.


## My custom recipes aren't working!

Toggle the debug option in the cellar module (growthcraft/cellar.cfg) and watch the console for error logs from Growthcraft (depending on your version of Forge, the logs may not be prefixed with Growthcraft, in that case lookout for keywords (fermenting, pressing, brewing etc..))

Growthcraft will log as best as it can the problems present in your custom recipe, if your JSON file is malformed, then the game will probably crash.


## Yeast/Culture Jar isn't creating anything!

The Culture Jar works on a very specific set of rules:
* The Jar MUST be placed into a specific set of biomes defined by the `growthcraft/cellar/yeast.json` config in order to create yest
* The Jar MUST be filled with a `YOUNG` Booze of your choosing.
* If you wish to duplicate, replicate a specific yeast, then you must FILL do the previous step and place the yeast you wish to dup., or rep. into the yeast slot, this will work REGARDLESS of biome.

In order to determine if a Booze is young, simply look at its name or description, it should include `Young` in its name or description `tags`


## How do I remove the Discard Button on Cellar blocks!?

Added in 2.5.0's development is a config option to disable the Discard button.


## Minecraft crashes with an error pointed at ItemKey something something

First up, we've tried my utmost hardest to make that class as bulletproof as possible since its used for ALL the Growthcraft Registry items. In the case that it DOES fail, it means it was used in a way not meant to be (passing a null ItemStack, or a ItemStack with an invalid item etc..), in that case ItemKey will play it safe and fail immediately, nothing is messier than a gameplay error caused by the Registries


## Why does Growthcraft crash on startup instead of just erroring in some cases?

`Fail fast and fail hard`, if you made a mistake in the Growthcraft's config, YOU SHOULD FIX IT.
If we kept ignoring these errors then your play experience would be greatly bogged down, instead we aim for correctness (correctness in that your settings "work", they don't have to make sense, they just have to "work").
No one likes bug reports which could have been solved by changing 1 line on the user's side.
So if Growthcraft crashes on startup be sure to read the logs thoroughly before deciding its a bug.
And always, ALWAYS try enabling Growthcraft's debug mode, its a very talky system so you'll see what its up to.


## I have a brilliant idea for a module!

Stop! TOMARE! Please read the [Module Contribution Guide](https://github.com/GrowthcraftCE/Growthcraft-1.7/wiki/Module-Contribution-Guide) first.

Did you tl;dr? Then we'll tl;dr your module idea as well.

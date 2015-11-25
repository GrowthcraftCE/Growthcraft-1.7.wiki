# TOC
* [IEffect API](#ieffect-api)

## IEffect API
If you'd like to create new item effects, then you can leverage Growthcraft's IEffect API in your project, or if you'd like to extend Growthcraft, the main interface `IEffect` has 2 methods, `apply`, and `getDescription`. `apply` takes a World, Entity, Random and an optional data Object

```java
void apply(World world, Entity entity, Random random, Object data);
void getDescription(List<String> list);
```

Now you must be saying "whats so great about 2 methods!?"

These 2 methods are more powerful than you think.

For example `EffectList` implements IEffect, it will `apply` each of its sub-effects to the target.

"Great, so you can apply multiple effects to a target, Woooop."

`EffectRandomList`, is similar to EffectList, however it randomly applies one of its sub-effects to the target.
`EffectAddPotionEffect`, as its name implies adds a PotionEffect to the target
`EffectRemovePotionEffect`, removes a potion effect from the target
`EffectChance`, as a chance of applying its sub-effect to a target.
`EffectNull`, I (IceDragon), don't like using `null`, I prefer the Null object pattern, so you can have an Effect that does nothing and says it does nothing, all without having to add some conditional.

Notice I mentioned "sub-effect", this means most of these effects are meant to be composed to create complex effects.
All of this is done by using a simple interface.

"That's pretty awesome!, but what about getDescription!?"

Get description has a similar benefit, you are only given a list, however, it doesn't mean the children of the effect have to get the same list, this allows you to patch their descriptions going up the line.

Lets say you have an EffectChance, which applies a EffectList, its description could look like this

```
25% of applying (
  Potion Effect #1
  Potion Effect #2
)
```

You could further place that `EffectChance` into a `EffectRandomList` along with another `Potion Effect`

```
Randomly applies one of (
  25% of applying (
    Potion Effect #1
    Potion Effect #2 
  )
  OR
  Removes "Poison"
)
```

Why stop there, you could wrap it in another chance!

As you can see, by creating a simple interface, you can create very complex and dynamic effects.

And you NEVER have to change your call signature
```java
myAwesomeEffect.apply(world, entity, world.rand, null);
```

Doesn't matter if myAwesomeEffect, is `EffectNull` or `EffectUberAwesomeThingThatWouldBringYourServerToItsKnees`
## Life Span
OpenCritters each have a "heart" with a set number of beats. The speed at which the heart beats is determined by its "Metabolism". Animations, critter sounds, mini-game speeds, and most time-based aspects of the game are affected by Metabolism.

## Critter Stats

There are three categories of stats for your critter. Energy, Health, and Power.

Health Stats are temporary measurements of a critter's health. These include Hunger, Happiness, and Boredom. The lower the Stat, the more likely the critter is to cry for attention or become sick.

Power Stats affect how quickly/slowly each Stat drains. **Ath**leticism affects Hunger, **Dis**cipline affects Happiness, and **Int**elligence affects Boredom. Each trait also affects other one other aspect of the game.

- Higher **Ath** reduces the chances of gaining weight from food, and increases the chances of losing weight from games. **hun** drains more slowly over time.
- Higher **Dis** reduces the chances that the critter will cry for attention when its stats are not low enough to warrant attention. **hap** drains more slowly over time.
- Higher **Int** increases the chances that the critter will "discover" a unit of medicine, which can be used for curing sickness and altering critter parameters. **bor** drains more slowly over time.

Energy Stats are info about the critter's body. They don't charge and drain the same way other Stats and Traits do.

- **Weight** affects the critter's **metabolism** and greatly affects how often the critter poops.
- **Metabolism** dictates the overall speed of the game. A lower number increases the frequency of heartbeats, the speed of certain cries and sounds, and the speed of some games.
- **Energy** is used to play games to make the critter healthier. If the **Energy** is maxed out, the critter will sometimes do things on it's own and gain bonuses!

## Growth and Evolution
As critters hit certain heartbeat goals, they will evolve through the stages of life. Critters all start as an egg, hatching into a starter breed. At each heartbeat goal, the game will calculate the next breed based on the current Energy, Health, and Power. Depending on how you care for and interact with your critter, you can achieve a variety of different breeds each time you play.

Each Breed has varying properties such as base Weight, Trait bonuses, unique effects, etc. that affect how easy or difficult different aspects of the game are.

There are six life stages in a critter's life. Egg, baby, teenager, adult, senior, and ancient (senior and ancient are not yet implemented).

### Breeds
* Babies
  * Goob
  * Wibbur
  * Xorby
* Teens
  * Snek
  * Shansy
  * Hwooty
  * Moops
  * Flip
  * Lugerd
* Adults
  * Tribbur

## Sickness
A critter with low health can become sick, and eventually die. Each critter has a "sickness threshold" determined by its weight and lifestage. If the critter's Health bar is below the threshold, there's a chance that it can get sick. The sickness threshold raises with each poop in the critter's play area that is not cleaned up. When the critter gets sick, it adds one "stack" of sickness. Each stack again increases the odds of getting sick again, and lowers the critter's metabolism. If the critter gets sick when it already has four stacks, it dies! The Meds item can be used to remove one stack of sickness.

## Food

There are three kinds of food you can feed your critter. They are infinite in supply. While Protein is basic food, Fats and Carbs are "candy" that should be used sparingly.

* Protein - Charges **hun**. Rolls against **Ath** to increase weight.
* Fats - Greatly charges **hap**. Drains **Dis**. Increases weight. Rolls against **Ath** to increase weight more.
* Carbs - Greatly charges **bor**. Drains **Int**. Increases weight. Rolls against **Ath** to increase weight more.

## Items
Whenever the Energy Bar is full, the critter has a chance of "discovering" and item. These items are added to the critter's pack (inventory) for later use. Some have to be used manually, and some have passive effects.
* Meds - Active - Consumable - Remove one stack of sickness.
* Soda - Active - Consumable - Temporarily boosts metabolism.
* Star - Active - Consumable - Boosts all Health Stats.
* Lab Kit - Passive - Permanent - Shows the numerical value of all of the critter's stats.
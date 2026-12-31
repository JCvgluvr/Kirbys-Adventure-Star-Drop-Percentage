# Kirby's Adventure — Star Drop Percentage

<p align="center">
  <img src="gameplay.png" alt="Kirby keeps Beam after taking damage in the Hierarchy 50/25 edition. The HUD shows five health points." width="768">
</p>

A ROM hack for Kirby's Adventure (NES) designed to make Copy Abilities less frustrating to keep while maintaining the game's original challenge.

**[Download v1.0.0](https://github.com/JCvgluvr/Kirbys-Adventure-Star-Drop-Percentage/releases/tag/v1.0.0)** · [Ability Rarity Guide](ABILITY-GUIDE.md) · [Checksums](CHECKSUMS.md)

Release files are provided as IPS patches only. **No ROM is included.**

## Screenshots

| Sword vs. Meta Knight | Wheel in Orange Ocean |
|---|---|
| [![Sword vs. Meta Knight](screenshots/full-size/sword-vs-meta-knight.png)](screenshots/full-size/sword-vs-meta-knight.png) | [![Wheel in Orange Ocean](screenshots/full-size/wheel-orange-ocean.png)](screenshots/full-size/wheel-orange-ocean.png) |
| **UFO in flight** | **Beam retained after damage** |
| [![UFO in flight](screenshots/full-size/ufo.png)](screenshots/full-size/ufo.png) | [![Beam retained after damage](screenshots/full-size/beam-retained-after-damage.png)](screenshots/full-size/beam-retained-after-damage.png) |

[Full-size PNGs (512×480)](screenshots/full-size/) · [Native NES PNGs (256×240)](screenshots/romhacking-net/)

## About the Hack

Have you ever obtained one of your favorite Copy Abilities, only to lose it moments later after taking damage?

In the original Kirby's Adventure, taking damage normally causes Kirby to lose his Copy Ability. And while there are other romhacks out there that take away dropped abilities entirely, I find that removes some of the gameplay loop that makes Kirby unique.

This hack introduces a probability-based system that allows Kirby to retain his abilities more often, without getting rid of the mechanic entirely.

The hack comes in six different editions, allowing you to choose the experience that best suits your playstyle.

## Flat Percentage Editions

The Flat Percentage editions give ordinary Copy Abilities an equal chance of being lost when Kirby takes damage, regardless of their rarity.

When Kirby takes damage and has four or five health points remaining, the chance of losing an eligible ability is only 10%.

When Kirby has three or fewer health points remaining, the selected edition's percentage takes effect.

| Remaining Health | 50% Edition | 25% Edition |
|---|---:|---:|
| 5 HP | 10% | 10% |
| 4 HP | 10% | 10% |
| 3 HP | 50% | 25% |
| 2 HP | 50% | 25% |
| 1 HP | 50% | 25% |

Each percentage edition comes in two variations. I believe that the 50%/25% ratio is the most fair, without being too easy.

### Protected Abilities

Crash, Mike and Light are protected from damage-related ability loss.

UFO receives special protection. Why? Because nothing is as disappointing as finding an ability as rare and as cool as UFO, only to get hurt and lose it right away! This hack makes sure UFO stays with Kirby at 2–5 HP. Any surviving hit that leaves Kirby at 1 HP, including a hit from 2 to 1, produces a recoverable UFO star under the game's normal star allocation rules.

### All Abilities

Crash, Mike, Light and UFO are also subject to the percentage-based ability loss system instead of receiving the additional protections of the Protected editions. UFO has no guaranteed drop at 1 HP.

Both flat variations use the ordinary damage-loss percentages for Sleep. Waking still ends Sleep normally.

## Ability Hierarchy Editions

The Hierarchy editions is what I'm most excited about with this hack! It introduces a more dynamic system based on how common or rare a Copy Ability is.

Abilities that are harder to obtain receive greater protection, rewarding players for finding and keeping them.

Two Hierarchy editions are available:

- **Hierarchy 50/25:** Common abilities have a 50% chance of being lost, while Rare abilities have a 25% chance. (My personal choice!)
- **Hierarchy 25/10:** Common abilities have a 25% chance of being lost, while Rare abilities have a 10% chance.

These probabilities take effect when Kirby has three or fewer health points remaining after taking damage.

| Remaining Health | 50/25 Common | 50/25 Rare | 25/10 Common | 25/10 Rare |
|---|---:|---:|---:|---:|
| 5 HP | 10% | 10% | 10% | 10% |
| 4 HP | 10% | 10% | 10% | 10% |
| 3 HP | 50% | 25% | 25% | 10% |
| 2 HP | 50% | 25% | 25% | 10% |
| 1 HP | 50% | 25% | 25% | 10% |

### Ability Classifications

| Common Abilities | Rare Abilities |
|---|---|
| Ball | Backdrop |
| Beam | Freeze |
| Cutter | Hammer |
| Fire | Throw |
| Fireball | Wheel |
| Hi-Jump | |
| Ice | |
| Laser | |
| Needle | |
| Parasol | |
| Spark | |
| Stone | |
| Sword | |
| Tornado | |

### Special Abilities

Both Hierarchy editions include the following exceptions:

- **Crash:** Protected from damage-related ability loss.
- **Mike:** Protected from damage-related ability loss.
- **Light:** Protected from damage-related ability loss.
- **UFO:** Protected above 1 HP, with a guaranteed recoverable ability star on a surviving hit that leaves Kirby at 1 HP.
- **Sleep:** Retains its original gameplay behavior.
- **Star Rod:** Retains its original final-battle behavior.

Normal ability consumption and other intended gameplay restrictions remain intact.

In all six editions, Mike keeps its remaining uses when retained or recovered. UFO expires at stage end. Select still drops a power wherever the original game allows it. The Sword offered for the Meta Knight duel stays protected from Select and damage. The Star Rod and fatal hits follow the original rules. All editions include the King Dedede inhale and spit correction.

## Ability Rarity Research

The Hierarchy system was developed using research conducted directly on the original game's data.

A total of 532 mapped ability placements across 39 stages were examined, taking into consideration enemy frequency, stage distribution, world distribution, accessibility and opportunities to reacquire abilities.

The final classifications also incorporate gameplay balancing decisions. For example, Wheel's 29 placements cluster in six stages, while Tornado has only six placements but a repeat pickup in the world 5 museum.

The [Ability Rarity Guide](ABILITY-GUIDE.md) lists every ability, the placement totals and where to find replacements.

## Which Edition Should I Choose?

| Edition | Recommended For |
|---|---|
| 50% Protected | Players who want a moderate reduction in ability loss with special ability protection. |
| 25% Protected | Players who prefer keeping their abilities considerably longer. |
| 50% All Abilities | Players who want moderate protection without additional special ability exemptions. |
| 25% All Abilities | Players who want greater protection without additional special ability exemptions. |
| Hierarchy 50/25 | Players who want a balanced experience that rewards obtaining Rare abilities. |
| Hierarchy 25/10 | Players who want maximum ability retention while maintaining a rarity-based system. |

## Installation

1. Obtain a clean copy of Kirby's Adventure (USA) (Rev 1) for NES. Keep the iNES header and verify the complete file's SHA-256 below.
2. Download your preferred IPS patch or the complete ZIP from [Releases](https://github.com/JCvgluvr/Kirbys-Adventure-Star-Drop-Percentage/releases/tag/v1.0.0).
3. Apply the patch to a copy using an IPS patching utility such as Floating IPS (FLIPS). Save the output under a new filename.
4. Check the patched file against [Checksums](CHECKSUMS.md) and open it using your preferred NES emulator.

**Clean ROM SHA-256**  
`a7a742f5288cd4ab220f530ee7c8d0e3714b8bf107e89c9bf03039217fec5829`

Apply only one edition to a clean ROM. Do not combine the patches.

## Compatibility and Testing

All six editions have undergone automated verification and human gameplay testing.

An automated Sleep contact replay showed a timing difference after Kirby woke. The same sequence appeared with the ability lookup shared by the earlier Protected editions and the original Sleep decision. Later animation, scrolling and enemy contact can occur on different frames from the clean game. Testing identified no gameplay defect from this variation.

The listed probabilities are nominal. The game's random number generator gives approximately 9.99% for the 10% setting across its full set of starting states.

## Credits and Acknowledgments

Star Drop Percentage by **JCvgluvr**. Thanks to HAL Laboratory and Nintendo for Kirby's Adventure, Kefka and windwaker101 for their game data notes, the Mesen team for the emulator and the [WiKirby](https://wikirby.com/wiki/Kirby%27s_Adventure) contributors for the stage and ability references.

## Disclaimers

Generative AI was used extensively throughout development, including reverse engineering, patch development, documentation, and bonus artwork. All gameplay decisions and final testing were directed and approved by JCVGLUVR.

I AM NOT A HACKER/PROGRAMMER, NOR DO I CLAIM TO BE!

If that doesn't bother you, then enjoy!

This is an unofficial, non-commercial fan modification.

Kirby's Adventure and its characters belong to their respective copyright holders.

Release files are provided as IPS patches only. No ROM is included.

Enjoy the adventure, and keep those Copy Abilities!

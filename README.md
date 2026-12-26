# Independent Fleet Operations

A mod for [Starsector](https://fractalsoftworks.com/) 0.98.5a. Form fleets that act on their own, give each a captain, and send them out to
work while you do something else.

**Early test version.** Automatic tests in the real game cover part of it, but nobody has played it from start to finish yet.
Back up your saves, and please report what goes wrong.

![A fleet on the Fleets tab](docs/ui-shots/2026-12-25-panel-fleet-1920x1080.png)

## What you can do

- **Form fleets** from your own ships at any time. You need no colony.
- **Give orders from anywhere** with the Fleet Command ability: salvage, survey, explore, trade, escort, patrol, guard, raid and
  hunt. With Nexerelin, also invade.
- **Hire captains** who gain levels and learn skills.
- **Order new fleets** at your colonies with heavy industry, and have them start work on delivery.
- **Queue and repeat orders.** Fleets resupply themselves, and retreat when they are hurt.

## Install

1. Install the required mods: **LazyLib**, **LunaLib** and **Ashlib**. Nexerelin is optional.
2. Download `IndependentFleetOperations.zip` from the [latest release](https://github.com/EF201/independent-fleet-ops/releases/latest).
3. Extract it into Starsector's `mods` folder and enable the mod in the launcher.

You can add the mod to a game you have already started. Don't remove it from a save that uses it.

**To update,** delete the mod's old folder from `mods` first, then extract the new one.

## First steps

1. Use the **Fleet Command** ability and open the **New fleet** tab.
2. Pick some ships, hire a captain and press **Create**.
3. On the **Fleets** tab, press **Give order**.

The [player manual](docs/manual.md) explains every order, the captains' skills, every setting, compatibility with other mods, and
the known limits. The [changelog](CHANGELOG.md) lists what changed in each version.

## Report a problem

[Open an issue](https://github.com/EF201/independent-fleet-ops/issues) with the mod's version, what you did, what happened, and the lines
of `starsector-core/starsector.log` around it that contain `ifo.`.

## License

[MIT](LICENSE).

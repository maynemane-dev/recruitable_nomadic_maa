# Recruitable Nomadic Men-at-Arms

A lightweight **Crusader Kings III** mod that expands access to several nomadic Men-at-Arms for eligible non-nomadic cultures.

## What It Does

The mod adjusts recruitment requirements and culture-tradition tooltips so that the following units can be recruited outside nomadic government:

| Culture tradition | Additional Men-at-Arms access |
| --- | --- |
| **Horse Lords** or **Devoted Horsemanship** | Torch Bearers |
| **Wolves of the Deep Steppe** | Steppe Raiders |
| **Iron Cavalry** | Heavy Horse Archers and Nomad Lancers |

The English localization also clarifies nomadic Men-at-Arms access provided by the **Nomadic Philosophy** trait and preserves restrictions such as the **Strength in Numbers** heavy-unit ban.

## Requirements

- Crusader Kings III
- Content and game definitions associated with **Khans of the Steppe**

The current files have been updated against the Men-at-Arms and culture-tradition definitions used by CK3 version **1.19.0.6**.

## Manual Installation

1. Download or clone this repository.
2. Copy both of these items into your Crusader Kings III `mod` directory:
   - `recruitable_nomadic_maa.mod`
   - the `recruitable_nomadic_maa` folder
3. Open the Paradox Launcher.
4. Add **Recruitable Nomadic Men-at-Arms** to a playset and enable it.

The `.mod` file and mod folder must remain beside each other for the launcher path to resolve correctly.

## Compatibility

This mod changes or redefines content from the following areas:

- `common/men_at_arms_types/09_mpo_maa_types.txt`
- the `tradition_horse_lords` and `tradition_mpo_wolves_of_the_deep_steppe` culture traditions
- selected English localization keys for the affected traditions and trait

Other mods that alter the same Men-at-Arms types, traditions, or localization keys may conflict. Load order can determine which definitions take effect, and a compatibility patch may be required.

## Reporting Problems

When reporting a problem, include:

- your CK3 version
- whether **Khans of the Steppe** is enabled
- your mod load order
- any other mods that change cultures or Men-at-Arms

Use the repository's [issue tracker](https://github.com/EIGHTFINITE/recruitable_nomadic_maa/issues) for reproducible bugs or compatibility reports.

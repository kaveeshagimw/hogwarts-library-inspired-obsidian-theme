# Hogwarts Library

A theme for the keeping of notes, after the manner of an old library.

> There is no need to call me "sir", Professor.
> — *a portrait, to a headmaster*

## Of the Properties of Moonstone

Powdered moonstone is the third ingredient of the Draught of Peace, added
*after* the syrup of hellebore and never before. The order matters: reverse it
and the draught turns, as [[Advanced Potion-Making]] warns at some length.

Three cautions are worth setting down here:

- The powder must be **ground fine**, not merely crushed.
- It is added off the heat, and stirred *anticlockwise*.
- A draught that has turned cannot be recovered. Begin again.

See also [[Hellebore]], [[Draught of Peace]], and an [unresolved note]() left
for later.

> [!note] On the keeping of notebooks
> A note you cannot find again is a note you did not take. Title it as you
> would look for it, not as you thought of it.

> [!warning] Do not substitute the syrup
> Hellebore syrup and hellebore essence are not the same reagent, whatever the
> apothecary tells you.

> [!tip] A quicker grind
> Two drops of water in the mortar will keep the powder from scattering.

> [!quote]
> It does not do to dwell on dreams and forget to live.

## The Standard Book of Spells

| Charm | Incantation | Year | Difficulty |
| --- | --- | :-: | --: |
| Levitation | *Wingardium Leviosa* | 1 | 2 |
| Unlocking | *Alohomora* | 1 | 3 |
| Disarming | *Expelliarmus* | 2 | 12 |
| Patronus | *Expecto Patronum* | 5 | 47 |
| Memory | *Obliviate* | 6 | 61 |

## Term Preparations

- [x] Order 40 lb of powdered moonstone
- [x] Replace the third cauldron
- [ ] Mark the fifth-year essays
- [ ] Write to the Board regarding the greenhouse
	- [ ] Costings
	- [x] Measurements

## A Charm, Written Out

Enchantments are best kept as code, so that nothing is mistranscribed:

```python
def levitate(target, caster, *, height=2.0):
    """Raise a target gently into the air."""
    if not caster.has_wand:
        raise ValueError("no wand, no charm")

    incantation = "Wingardium Leviosa"
    swish, flick = True, True

    return {
        "target": target,
        "height": height,
        "words": incantation,
        "movement": (swish, flick),
    }
```

Inline, one writes `Wingardium Leviosa` with a swish and a flick, and the
`height` argument is given in metres.

### Smaller Matters

#### A Fourth Level

##### A Fifth, in Small Capitals

###### And a Sixth, Quieter Still

Ordinary prose sits here, so the measure of a line may be judged: the width of
the column, the leading between the lines, and whether the parchment is restful
to read by candlelight for an hour together.[^1]

Terms worth tagging: #potions #year-five #to-mark

---

[^1]: Footnotes are set smaller, as end matter in a printed book is.

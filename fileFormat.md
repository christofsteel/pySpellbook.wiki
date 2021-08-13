# File Format
## Dataset
A Dataset is simply a list of spell objects.
### Spell
A Spell object contains all data for a spell. Evey spell must be identifiable by its name, rulebook and game system. There may be multiple spells called "Cure Lesser Wounds" published in different sourcebooks, but only one "Cure Lesser Wounds" in the "Core Rulebook" for "Pathfinder".

A spell object has the following attributes:

 * rulebook (String): The published rulebook (e.g. `"Core Rulebook"`) (Must not be empty)
 * system (String): The game system (e.g. `"Pathfinder"`) (Must not be empty)
 * name (String): The name of the spell (e.g. `"Cure Lesser Wounds"`) (Must not be empty)
 * school (String): The school of the spell (e.g. `"Transmutaion"`) (Should not be empty)
 * subschool (String): The subschool of the spell (e.g. `"healing"`)
 * descriptors (String or List of Strings): Either a comma seperated string of spelldescriptors, or a list of spelldescriptors (e.g. `"Evil, Chaos"` or `["Evil", "Chaos"]`)
 * classes (List of Lists of String and Integer): A list of classes and spelllevels (e.g. `[["Wizard", 1], ["Sorcerer", 1], ["Bard", 2]]`)
 * verbal (Boolean): True, if the spell has a verbal component
 * somatic (Boolean): True, if the spell has a somatic component
 * arcane_focus (Boolean): True, if the spell requires an arcane focus
 * divine_focus (Boolean): True, if the spell requires an divine focus
 * material (Boolean): True, if the spell has a material component
 * material_text (String): The material or the focus for the spell
 * xp_costs (Boolean): True, if the spell has a XP cost
 * cast_time (String): The casting time of a spell (e.g. `"1 standard action"`)
 * spell_range (String): The range of the spell (e.g. `"close (25 ft. + 5 ft./2 levels)"`)
 * effect (String): The effect of the spell (e.g. `"One summened swarm"`)
 * area (String): The area of effect the spell (e.g. `"20-ft.-radius spread"`)
 * target (String): The target of the spell (e.g. `"You"`)
 * duration (String): The duration of the spell (e.g. `"10 min. (D)"`)
 * save (String): The conditions of a saveing throw (e.g. `"Will negates"`)
 * spell_res (String): If the spell has to overcome spell resistance (e.g. `"Yes"`)
 * text (String): The actual description of the spell. You can use HTML here. To work well with the templating engine, use `<p>` tags to indicate paragraphs, even if it is only one paragraph.

## Spellbook
The spellbookfile is just another json file. A Spellbook has the following attributes:

 * author (String): The author of the spellbook
 * title (String): The name of the spellbook
 * spells (Object): See next section

### Spells object
The attributes of a spells object are names of classes, which are objects with spelllevels as attributes, wich are lists of lists of a rulebook, a game system and a spell name. To easier understand this, here is an example of a spellbook:

    {
      "author": "Sir Castalot",
      "title": "Fire and Flames",
      "spells": {
        "Sorcerer": {
          "0": [ ["Core Rulebook", "Pathfinder", "Mage Hand"], ["Core Rulebook", "Pathfinder", "Open/Close"] ],
          "1": [ ["Core Rulebook", "Pathfinder", "Color Spray"], ["Player's Handbook", "D&D3.5", "Haxxed Spell"] ]
        },
        "Wizard": {
          "9": [ ["Homebrew", "Pathfinder", "Galactic Destroyer"] ]
        }
      }
    }
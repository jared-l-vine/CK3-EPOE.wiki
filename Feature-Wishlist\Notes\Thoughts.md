The following is an informal description of everything I'd like to do with this mod.

# Map

Implement the rest of the map of Creation, one direction at a time. Requires province map, heightmap, etc.

Yushan/the Wyld/the Underworld/Malfeas will exist purely as flavor and as references/elements within decisions, events, etc.

## Bookmarks

### The Realm

Mnemon - Probably pretty easy. You have the 'Blood of the Scarlet Empress' trait, which grants you a variety of buffs and striking red hair. You have a massive amount of resources at your disposal, including powerful artifacts. You're high Essence, have great stats! Your only real downside is maybe that people don't like you all that much? But you have a lot of Dread, so who cares?

Tepet Fokuf - Basically, ultrahardmode. Zero legitimacy, saddled with the 'mere regent' trait which massively reduces your levies and taxes, controlling only the Realm empire title, the Scarlet Prefecture, and nothing else. The only thing protecting you is the Realm Civil War struggle making declaring war against you prohibitively expensive- at first.

## Empires

### The Realm

The big one. Covers the entirety of the Blessed Isle.

### Prasad

### The Haslanti League

Uncreated title.

### The Hundred Kingdoms

Uncreated title. Not sure if the 'kingdoms' should actually be considered kingdom-tier titles or not.

# Cultures

## 'Shogunate' Heritage

Encompasses the Realm, Lookshy, and many satrapial provinces like Cherak.

Big action item: Get Dynastic names to appear first. Gonna generally need to make a pass on how names are displayed.

### Realm

Needs further breakdown so the Realm isn't culturally homogeneous. EX3 - The Realm suggests a hybrid culture on the western end of the Blessed Isle between the main Realm culture and immigrants from the West.

# Religion

## Immaculate

Not really sure how to structure this. I'm inclined to say that 'Immaculate' is the family, with 'Immaculate Philosophy', 'Immaculate Faith', and 'Pure Way of Prasad' being root religions. Unclear what individual faiths would be within those religions.

Some potential individual faiths are the Cult of Hesiesh Unconquered and the Cult of the Empress

## Threshold Cults

Lots of possibilities here, broadly broken up into root religions based on direction. From there, individual faiths follow individual gods or groups within Creation. One major example might be the 'Northern Cults' religion having the 'Haslanti Ennead' as a faith.

Threshold Cults are henotheistic and should be largely tolerant of one another.

## Oblivion

For the hypothetical future that involves deathlords, deathknights, and their followers. Evil to all non-Oblivion faiths, hostile to each other.

# Exaltation

Exaltation is, at its core, a set of traits that characters can acquire. For now, focus on Dragon-Blooded.

## Gaining Exaltation

### General

When a character becomes Exalted, give them an Essence Fever modifier for a few years that greatly increases things like prowess and hostile scheme chance, while also increasing their chance of being injured/captured in battle and decreasing scheme secrecy.

Try to make the AI act more erratically while this modifier applies if possible.

### Dragon-Blooded

Characters, when born, get some sort of flag that determines whether or not they'll eventually exalt. Calculate odds based on a character's last few generations of ancestors. Weight the various Aspects accordingly.

If a character is going to Exalt, randomly determine what age they will, between 9 and 20. Trigger an event on the chosen year, but have a chance to trigger early if the character experiences a particularly stressful or traumatic experience (stress break is a good trigger for this)

## Mechanics

Each exaltation trait has an XP track called Essence. Upon gaining the trait, characters have 0 XP and are Essence 1. Characters very gradually accumulate XP year after year, but can accumulate it more quickly by engaging in Exalted-specific events, decisions, interactions, etc.

### Essence

Exalted characters have motes of essence based on the level of their exaltation trait. Motes gradually regenerate over time. (1 per year? Per month? Slowly enough that spending one matters, and minimizes busywork for the player to manage.)

### Charms

A big complicated system I'd really like to implement, probably way too difficult to do right now.

Short version is a custom UI panel that has a few tabs with a few different types of charms the player can learn, with their number of choices largely driven by their Essence. Some are passive and permanently active, granting ongoing modifiers once enabled. Others can be turned on by spending a mote, and remain on for some period of time.

**Ox-Body Technique**: Permanent, grants health boost.

**Presence Excellency**: -1 mote, +X Diplomacy for one year.

**Bureaucracy Excellency**: -1 mote, +X Stewardship for one year.

**Socialize Excellency**: -1 mote, +X Intrigue for one year.

**War Excellency**: -1 mote, +X Martial for one year.

**Lore Excellency**: -1 mote, +X Learning for one year.

**Melee Excellency**: -1 mote, +X Prowess for one year.

**Integrity Excellency**: -1 mote, +X hostile scheme resistance for one year.

**Guarded Mind Meditation**: -1 mote, -X stress instantly, -X% stress gain for one year.

## Events/Interactions/Decisions

Enable 'enough of this' option for things like duels, where you can spend a mote to more or less automatically succeed in a duel against mortals.

# Activities

## The Wyld Hunt

Available to Shogunate-heritage characters or characters whose liege is Shogunate-heritage (to enable it for characters within a satrapy). An activity, just like regular hunting, with its own Shikari trait that gains XP as you participate. The basic, safe version is about rooting out mortal heretics, improving county control or conversion to an Immaculate religion, stuff like that. Hunting a demon or other creature of darkness is also a 'basic' option.

Hunting a proper Exalted anathema requires the equivalent of a 'Legendary Sighting' modifier like with the regular hunting activity. High risk, high reward, results in prestige and claiming artifacts and such.

If Solars are implemented, the Wyld Hunt becomes a casus belli against landed Solars.

# Artifacts

## Materials

Five magical materials, of course. Feathersteel. Chiaroscuro glass.

Maybe going on certain activities can yield unique magical materials?

## Mechanics

Weapons made of the magical materials can only be equipped to a character with motes of essence, and requires the commitment of 1 mote while equipped.

Artifacts can be made through the 'commission an artifact' decision as normal, but only characters with the correct 'artificer' trait can create magical artifacts.

# Buildings

Manses! Restoring a manse and constructing a new one should be a pretty major undertaking.

Realm secondary schools. Not sure how possible it is to send a character to school for a few years.

# Struggles

## The Realm Civil War

Big Struggle. All characters within the Blessed Isle of the Realm culture are considered 'involved'. All non-Realm characters in the Blessed Isle are considered 'interlopers'.

### Maneuvering Phase

Dynasties focus on building up their power. Improves marriage acceptance, more or less forbids declaring war against other involved characters, improves county development, etc.

### Fracturing Phase

Dynasties begin open hostilities with each other. Decreases the cost of declaring war and breaking truces.

### Ending: Claim the Scarlet Throne

Merely holding the Realm's empire title is insufficient. The current holder will have substantially reduced taxes and levies thanks to the 'mere regent' modifier. But a character with some combination of sufficient territory, prestige, piety, renown, and/or legitimacy who holds the title (and the Scarlet Prefecture title) can be recognized as true successor to the Scarlet Empress.

### Ending: Shatter the Realm

If, during the Fracturing phase, enough hostile action takes place, a special 'shattering' ending occurs. The Realm empire title is destroyed, county development and control drops across the entire Blessed Isle.
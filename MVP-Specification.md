Game Design Document: The Shaper's Legacy
Minimum Viable Product (MVP) Specification - v0.5
Goal: To validate the core loop of a player-god, defined by a specific Divine Domain, creating a symbolic conduit to guide a tribe toward agriculture.

1. Player God Setup (NEW)
The Divine Domain: Before the simulation begins, the player will choose a "domain" for their god. This choice is primarily cosmetic for the MVP but sets the theme for their powers and symbols.

Examples: The Domain of Flora (plants, flowers), The Domain of Insects (moths, beetles), The Domain of Celestia (stars, comets), The Domain of Stone (crystals, geology).

Engine: Unity.

Starting State: A nomadic tribe of 15 individuals wanders a procedurally generated map. They are a secular society.

MVP "Win" Condition: Guide the Progeny to:

Discover "Basic Agriculture."

Build their first "Farm Plot."

MVP "Lose" Condition: The entire tribe is wiped out.

2. Core Systems
The Belief System & The Divine Conduit
The Tribe has a collective Belief Meter (0-100), starting at 0.

The First Miracle: The player cannot act until the tribe faces a crisis (e.g., mass starvation). When this happens, the "Great Miracle" power becomes available.

The Manifestation: When the Great Miracle is used, it leaves behind a physical manifestation of the player's power, themed to their Divine Domain. This is the Divine Conduit.

Example: A Flora god might sprout a perpetually glowing, otherworldly flower. A Stone god might cause a flawless, humming crystal to rise from the earth.

The Conduit's Role:

Faith Generation: The Conduit itself passively generates Faith. Progeny members who come near it may stop to observe it, temporarily boosting Faith generation.

Belief Anchor: The Conduit's existence solidifies the god's presence and prevents Belief decay.

The Invention System & The First "Shaman"
Progression: The goal is discovering Basic Agriculture.

The First Follower: After the Conduit appears, one individual becomes fascinated with it, becoming the tribe's self-appointed Shaman.

Discovery: The player uses Whisper of Insight, and the Shaman interprets the signs to make discoveries. The Conduit is the source of power; the Shaman is the interpreter.

3. Core Agent (Progeny) AI
Standard Behaviors: Wander, forage, rest, react to crisis.

New Behavior: Observe Conduit. Idle agents have a chance to fulfill a "Wonder" need by observing the Divine Conduit.

The Shaman Role:

A standard tribe member who self-selects into the role.

Prioritizes studying the Conduit and investigating the player's "whispers."

4. Player God Powers (Revised Manifestation)
Great Miracle: Gift of Sustenance (One-Time Use)

Effect: Creates a massive oasis of food. Critically, it also creates the Divine Conduit at the epicenter, themed to the player's chosen Domain. Grants the initial Belief.

Cost: Free.

Influence: Whisper of Insight (Channeled via Conduit/Shaman)

Effect: The player targets an element in the world (e.g., wild wheat). A faint, temporary symbol of the god's domain appears over the target (e.g., a ghostly bird for a Sky god, a swarm of glowing moths for an Insect god). The Shaman sees this as a sign and is compelled to investigate, leading to a "revelation" that boosts discovery.

Cost: Faith.

Influence: Soothe Ailment (Channeled via Conduit/Shaman)

Effect: The player targets a sick Progeny member. The Shaman feels an urge to gather special components near the Conduit (e.g., glowing moss for a Flora god, a fallen feather for a Sky god) and bring them to the target to perform a healing rite.

Cost: Faith.




1.  **The Domain of Flora:** The quintessential "gardener" domain. Your influence is felt in impossible growth and life.
    * **Theme:** Life, growth, nature, healing, seasons.
    * **Visuals:** Glowing flowers, twisting vines, ancient trees, seeds of light.

2.  **The Domain of Stone:** A god of permanence, patience, and the deep earth.
    * **Theme:** Stability, memory, strength, mountains, caves.
    * **Visuals:** Humming crystals, balanced rock formations, geometric patterns, glowing geodes.

3.  **The Domain of Sky:** A god of the winds, storms, and the open expanse above.
    * **Theme:** Freedom, change, vision, sound, weather.
    * **Visuals:** Spectral birds, gusts of wind carrying colored leaves, miniature clouds, feathers of light.

4.  **The Domain of Water:** A god of the flowing rivers, the still ponds, and the life-giving rain.
    * **Theme:** Healing, adaptation, secrets, cycles, cleansing.
    * **Visuals:** Ripples in the air, ever-flowing springs, spectral fish, beads of dew that catch the light.

5.  **The Domain of Celestia:** A god of the stars, comets, and the silent movements of the cosmos.
    * **Theme:** Knowledge, fate, mystery, light, time.
    * **Visuals:** Shooting stars, shimmering constellations, pools of starlight, fragments of a meteorite.

6.  **The Domain of Fungi:** A god of the hidden connections, the quiet growth in the dark, and the cycle of decay and rebirth.
    * **Theme:** Community, secrets, transformation, poison, medicine.
    * **Visuals:** Bioluminescent mushrooms, puffs of glowing spores, intricate mycelial network patterns.

7.  **The Domain of Beasts:** A god of the untamed wilds, of primal instinct and the great hunt.
    * **Theme:** Strength, instinct, survival, the food chain.
    * **Visuals:** The spectral form of a great stag or wolf, glowing paw prints, the sound of a majestic animal's call.

8.  **The Domain of Fire:** A god of the hearth, the volcano, and the spark of creation.
    * **Theme:** Passion, creation through destruction, industry, warmth, community.
    * **Visuals:** An ever-burning flame that needs no fuel, wisps of smoke that form shapes, warm obsidian stones.

9.  **The Domain of Shadow:** A god of twilight, secrets, and the things unseen. Not evil, but subtle and elusive.
    * **Theme:** Mystery, stealth, dreams, fear, protection.
    * **Visuals:** Patches of unnatural darkness, fleeting shadows that move on their own, illusions of movement at the edge of sight.

10. **The Domain of Insects:** A god of the swarm, the small, and the overwhelmingly numerous.
    * **Theme:** Community, diligence, interconnectedness, adaptation.
    * **Visuals:** Swarms of glowing moths, a spectral beetle, crystalline hives, intricate geometric patterns like a spider's web.
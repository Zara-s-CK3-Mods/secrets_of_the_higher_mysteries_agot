Plans 
# Dreams 
    - Assassination Plot Trigger 
    - Assassination Plot Defence Trigger
    - Seduce Plot Trigger
    - Seduce Plot Defence Trigger
    
# Blood 
    - sacrifical blade 
# Shadow 
    - Shadow Soldiers 
    - Shadow Assassination Plot Trigger Event 
    - Item Shadow Infusion

# Transmutation
    - Alchemical Soldiers
    - Crafting Ingredients 
    - Conjure Potions = Healing, Longevity, Miscast Healing 

# Fire
    - Firestorm Situation
    - Fire Assasination Plot Trigger
    - Item Fire Infusion

# Air 
    - Hurricane Situation
    - Air Assasination Plot Trigger
    - Item Air Infusion

# Water 
    - Flooding Situation
    - Water Assasination Plot Trigger
    - Item Water Infusion

# Religion - for when AGOT updates to the 1.20 faith system
AGOT 0.5.2.1 is still on 1.19 religion files. In 1.20 the layout is Religion > Faith > Rite:
tenets moved to common/religion/tenet_types and sit on Rites, and new folders are faith_types, rite_types, rite_names.
Keep to the usual rules: each override in its own file, no AGOT faith overrides unless unavoidable.

## 1. Migration (things that break when AGOT updates)
    - Tenet checks: `has_doctrine = tenet_x` no longer works -> `rite = { rite_has_tenet = tenet_x }`
        - 00_prison_interactions.txt: tenet_extinction_of_dharma (5), tenet_cranial_trophies (2), tenet_communal_possessions (1)
        - single_combat_events.txt: tenet_cranial_trophies (3)
    - Doctrine checks: faith-wide doctrines stay `has_doctrine`; Rite-specific ones become `rite = { rite_has_doctrine = x }`
        - check where AGOT puts its pantheon doctrines (doctrine_pantheon_drowned_god, _storm, _the_seven_drowned_god in 00_prison_interactions.txt)
        - kinslaying, pluralism (00_prison_interactions.txt), doctrine_theocracy_temporal (00_grant_titles_interaction.txt)
    - has_doctrine_parameter: unchanged in 1.20 (still checked on the character), no work needed
    - Most of the above are in vanilla/AGOT override copies (see edied_files.txt): re-copy from the updated AGOT and re-apply the SOTHM edits
    - Dead vanilla checks that never match under AGOT, map to AGOT faiths or drop:
        - birth_events.txt: religion_tag germanic (8), christianity (8), judaism (3), buddhism (2), islam (1)
        - 20_health_triggers.txt: faith:armenian_apostolic
        - single_combat_events.txt: religion:germanic_religion
    - Check these AGOT keys still exist: faith:fots_seven, faith:valyrian_pan_freehold (00_agot_dragon_effects.txt), religion:the_seven_religion (birth_events.txt)

## 2. Sorcery stance (new parameters, so SOTHM checks one thing)
    - SOTHM currently leans on vanilla witchcraft_accepted / witchcraft_illegal (blood sacrifice activity, zz_valyria_magic decisions)
    - Add our own parameters, set by the tenets below: zz_sorcery_revered / zz_sorcery_accepted / zz_sorcery_shunned / zz_sorcery_criminal
    - Wrap in one scripted trigger per stance (OR'd with the witchcraft parameters), used by casting opinion, piety, discovery and crime
    - Open question: a Sorcery doctrine group would need defaults on AGOT faiths (= faith overrides); tenets avoid that

## 3. Magic tenets (common/religion/tenet_types/zz_valyria_magic_tenets.txt)
    - tenet_zz_blood_rites (blood) - cheaper sacrifices, piety from the blood sacrifice activity
        - fits: valyrian_pan_freehold, yt_court_bloodstone, eldritch_bloodgod
    - tenet_zz_sacred_flame (fire) - fire spells give piety, red priests as court mages
        - fits: rhllor_asshai, rhllor_fc, rhllor_fots, rhllor_hyrkoon
    - tenet_zz_faceless_arts (shadow, take face) - shadow magic and face-taking accepted
        - fits: fc_pan_faceless
    - tenet_zz_greensight (dream) - stronger dream prophecies, cheaper dream spells
        - fits: old_gods_children, other old_gods_* via reform
    - tenet_zz_drowned_mysteries (water) - water spells at sea and coast
        - fits: drowned_god, storm_god
    - tenet_zz_undying (alchemy, dream) - alchemy and longevity
        - fits: qh_warlock
    - tenet_zz_dragonbinding (dragon) - dragon magic
        - fits: valyrian_pan_dragon, fots_dragon
    - tenet_zz_sorcery_anathema - shuns all magic, bonuses against mages (the Seven, the Faith Militant)
    - Each sets one of the stance parameters from section 2; can_pick gated on SOTHM knowledge so they don't flood vanilla-style reforms

## 4. Magic Rites (common/religion/rite_types/zz_valyria_magic_rites.txt)
    - Scripted Rites with convert = no / create = no, made in play with create_rite_from_type (no AGOT faith overrides):
        - Shadowbinders of Asshai (faith rhllor_asshai) - shadow + fire
        - The Undying (faith qh_warlock) - alchemy + dream
        - Fourteen Flames (faith valyrian_pan_freehold) - blood + fire + dragon
        - The Greenseers (faith old_gods_children) - dream
    - Decision "Found a Sorcerous Rite": high magic level + school mastery + piety, creates the Rite above for the caster's faith
    - common/religion/rite_names: names for dynamic Rites founded by mages, keyed on the magic tenets (e.g. "the Blood-Bound")

## 5. Faith flavour in the magic loc
    - Can be done NOW, no AGOT update needed: faith-specific lines in the casting custom loc
      (zz_valyria_magic_casting_custom_loc.txt) with triggers on `faith = faith:x` / `religion = religion:x`
        - R'hllor invocations, "Valar morghulis" for the Faceless, the Drowned God's "What is dead may never die", Old Gods weirwood lines
    - After the update: the faith `localization = { }` block allows [Faith.Custom('key')] lookups, but needs faith overrides - prefer custom loc

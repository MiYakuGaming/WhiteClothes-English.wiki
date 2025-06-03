# **Version 1.0.5 Update Notes**  

**Feature Implementation**  
Added Steam Cloud Save functionality for saving/loading progress.  
Note: Syncing requires at least one save slot to be saved in this version or later.  

**Balance Adjustments**  
Reduced MP consumption of Lara's skill "Vanishing Magic."  
Modified Milne's passive "Purification" effect to apply only during attack skills.  
Altered Lux's passives "Softening Water" and "Fury of Flame" effects to activate exclusively with weather-based attack skills.  

**Bug Fixes**  
Resolved an issue where game-play time exceeded a certain threshold, causing the counter to accelerate or stall entirely beyond specific durations.  
Fixed freezing when only one party member remains and leaves while menu is open.  
Corrected miscalculations for speed-changing passives that were amplified compared to previous versions.  
Addressed a bug where overlapping effects of different category-targeting passives (e.g., "Anima Mastery II" vs. "Leaf Branch Mastery II") caused unintended cross-category application, with CT reduction erroneously applied to the wrong skill set.  
Fixed an issue where Lara's "Vanishing Magic" did not consume MP as intended.  
Updated image assets for Lara's "Fortune Roulette."  
Resolved a bug where Milne's passive "Economical Escape" failed to apply MP penalties when Lara used "Vanishing Magic," despite being active.  
Added data restoration logic for items dropped by revived enemies that were previously inaccessible due to this bug, specifically implementing candy assignment processing.  
Fixed an overlap issue where applying status effects via attacks and triggering state anomalies like "Sleep" caused unintended simultaneous removal of applied statuses.  
Corrected activation issues with Lux's passive "Weather Mastery I Lv.9."  
Adjusted incorrect card visuals in Blackjack mode.  
Modified dialogue sections to prevent characters from speaking before being added as party members.  
Optimized map collision detection for smoother game-play.  
Fixed typos and formatting errors throughout the game.  

***


# **v1.0.3 Update Content**  

**Feature Implementation**  
Added an option to toggle VSync on/off in settings (Try it if screen tearing is noticeable).  

**Balance Adjustments**  
HP values for some bosses have been adjusted.  
Reduced damage multiplier for Ul's skills "Flame Drive," "Freeze Drive," and "Shock Drive."  
Fixed the issue where Poteko's skill "Lick" would cause a 4x Weakness multiplier exceeding 1.5 times.  

**Bug Fixes**  
Resolved freezing during command selection when Lux has passive abilities "Field Temporal" or "Field Luminant" equipped while using Boom Stick.  
Fixed an issue where Milne would not get out of bed in the opening cutscene for certain language regions.  
Addressed a bug where one counterattack with different activation conditions wouldn't trigger if another was active.  
Corrected incorrect icon display for some equipment items.  
Adjusted map collision detection.  
Fixed typos and grammar errors.  

***


# **v1.0.2 Update Content**  

**Adjustments**  
When all enemies are defeated, damage from poison is no longer applied.  
Reduced the severity of early-game poison damage.  
Slightly reduced visual effects (lighting) on maps.  
Decreased the number of enemy symbols in dungeons.  
Slowed down the speed of enemy symbols during tracking.  
Increased the likelihood that front-line units are targeted by enemies.  

**Bug Fixes**  
Fixed an issue where character levels were not displayed properly in equipment screens and other menus under certain operations.  
Resolved a bug where skills from equipped items remained active even after unequipping, erroneously applying to auto-attack (Auto).  
Corrected display issues for new party members' status changes when visiting shops.  
Fixed incorrect attribute values on some weapons.  
Adjusted debuff effects so they no longer apply during all actions.  
Removed unintended residual buffs that persisted after removal.  
Ensured equipment change status updates reflect the correct preset (Preset1) regardless of active Preset settings.  
Corrected movement issues where enemy symbols blocked character movement.  
Fixed an issue causing formations to unintentionally revert to "Free Fight" mode under certain conditions.  
Addressed a bug where materials worth over 1,000 each were not converted into candies and caused the gauge to exceed 500.  
Improved collision detection in maps for better movement accuracy.  
Corrected typos and formatting errors. 
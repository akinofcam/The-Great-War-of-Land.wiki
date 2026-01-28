# THE GREAT WAR OF LAND - Mechanics & Systems Document

## 1. CORE MECHANICS OVERVIEW

### 1.1 Three Pillar Gameplay Systems
1. **Exploration & Discovery:** Freely explore five islands, find secrets, discover hidden content
2. **Criminal Enterprise:** Build criminal empire through heists, property ownership, and street activity
3. **Military Progression:** Enlist in military, engage in large-scale warfare, earn military rank

---

## 2. MOVEMENT & TRAVERSAL MECHANICS

### 2.1 On-Foot Movement
- **Walking/Running:** Standard directional movement
- **Sprint:** Togglable sprint with stamina bar (120 seconds maximum before fatigue)
- **Crouching:** Silent movement, slower speed, better accuracy
- **Prone:** Complete concealment, extreme accuracy bonus, slowest movement
- **Jumping:** Standard traversal, 8-foot max height, damage from 4+ story falls
- **Parkour Climbing:** Wall climbing, ledge vaulting, scaffolding traversal
- **Swimming:** Full underwater navigation, drowning after 60 seconds without air
- **Diving:** Deep underwater exploration, special equipment for extended diving

### 2.2 Vehicle Movement Mechanics
- **Entry/Exit Animation:** Contextual animations based on vehicle type
- **Vehicle Momentum:** Physics-based movement requiring turning radius adjustment
- **Collision Damage:** Contact with objects damages both vehicle and player health
- **Vehicle Degradation:** Visible damage accumulates with impacts
- **Wheel Traction:** Different surfaces affect grip (wet roads are slippery)
- **Weight Distribution:** Cargo affects handling and acceleration
- **Ramming:** Use vehicles as weapons, ram through obstacles
- **Ejection:** Intense crashes eject player from vehicle

### 2.3 Fast Travel System
- **Unlockable Locations:** Discover landmarks to unlock fast travel
- **Menu System:** Map-based selection of destinations
- **Animated Travel:** Cutscene showing travel (can skip)
- **Cost:** In-game currency per destination, distance-based pricing
- **Time:** 1-5 minutes in-world time per journey
- **Restrictions:** Cannot fast travel during active mission or law enforcement pursuit

---

## 3. COMBAT MECHANICS

### 3.1 Gunplay System
- **Aiming:** Two modes - hip fire accuracy (low accuracy) and aimed fire (high accuracy)
- **Spread Pattern:** Bullets spread from center reticle based on weapon and stance
- **Recoil:** Guns move upward after each shot, recoil increases with fire
- **Bullet Penetration:** Some ammunition pierces through obstacles and enemies
- **Ricochet:** Bullets bounce off certain surfaces
- **Headshot Multiplier:** 2x damage for head hits
- **Critical Hits:** Random chance for extra damage hits (10-20% of shots)

### 3.2 Weapon Categories

#### **Pistols**
- One-handed firearms, can dual-wield
- Low damage, good accuracy, fast reload
- Examples: 9mm, Magnum, Machine Pistol

#### **Submachine Guns**
- Fast fire rate, moderate damage
- Good for close-quarters combat
- Examples: Uzi, MP5, Skorpion

#### **Rifles**
- Medium-high damage, moderate-high accuracy
- Effective at all ranges
- Examples: M16, AK-47, Scar-H

#### **Assault Rifles**
- Balanced damage, good accuracy, moderate fire rate
- Versatile for any situation
- Examples: AR-15, FAMAS, G36

#### **Sniper Rifles**
- Extreme damage, high accuracy, slow fire rate
- One-shot kills on body shots at long range
- Requires time to aim (zoom mechanics)
- Examples: CheyTac, Barrett M82

#### **Shotguns**
- Extreme close-range damage, wide spread
- Limited range effectiveness
- Slow reload, pump-action mechanics
- Examples: Combat Shotgun, SPAS-12

#### **Light Machine Guns**
- High fire rate, moderate damage, large magazine
- Heat accumulation (barrel overheats with sustained fire)
- Slow movement while shooting
- Examples: M249, PKM

#### **Explosives**
- Grenades: Timed explosive with arc trajectory
- Rocket Launchers: High damage, slow reload, splash damage
- Turrets: Deployable automated weapons
- Mines: Proximity or pressure-activated explosives
- C4: Remote detonation explosive

### 3.3 Melee Combat
- **Unarmed:** Fists for non-lethal combat
- **Melee Weapons:** Bats, knives, crowbars, sledgehammers
- **Execution:** Quick takedowns on unaware enemies
- **Strength:** Melee damage increases with strength attribute
- **Takedown Animation:** Context-sensitive finishing moves

### 3.4 Damage System
- **Health Points:** 100 base, can expand to 200+ with armor/perks
- **Armor System:** Protective gear absorbs 30-70% damage depending on type
- **Bleeding:** Sustained damage over time from bullet wounds
- **Broken Limbs:** Damaged limbs reduce movement/accuracy
- **Status Effects:** Poison, fire, electrical damage have secondary effects
- **Regeneration:** Health slowly regenerates (only in civilian mode, not military)

### 3.5 Cover & Concealment
- **Dynamic Cover:** Any object can provide partial protection
- **Cover Peeping:** Lean out to shoot while minimizing exposure
- **Suppression:** Being shot at causes vision blur and reduced accuracy
- **Hiding:** Bushes, closets, under beds for complete concealment
- **Stealth Detection:** Eyes above head show detection status
- **Detection Levels:**
  - Undetected (No detection)
  - Suspicious (Yellow alert)
  - Detected (Red alert, combat starts)

---

## 4. STEALTH SYSTEM

### 4.1 Detection Mechanics
- **Line of Sight:** NPCs detect through visual line of sight only
- **Sound Distance:** Noise level increases detection chance (running louder than walking)
- **Light Detection:** Darkness reduces detection range by 50%
- **Detection Radius:** Variable by NPC type (civilians 20m, guards 50m)
- **Detection Time:** Takes 2-3 seconds for NPC to confirm suspicion

### 4.2 Stealth Actions
- **Silent Takedown:** Eliminate unaware enemies silently
- **Distraction:** Throw objects to divert NPC attention
- **Disguise:** Steal NPC clothing for faction-specific access
- **Hacking:** Disable cameras and security systems
- **Silenced Weapons:** Reduce gunshot noise level dramatically
- **Noise Suppression:** Equipment that minimizes detection noise

### 4.3 Stealth Consequences
- **Alarm:** Once detected, alert spreads to nearby NPCs
- **Lockdown:** Facility may lock doors/call reinforcements
- **Wanted Level:** Alerts law enforcement if civilian NPCs witness crime
- **Escape Routes:** Must flee area or eliminate all witnesses

---

## 5. POLICE HEAT & WANTED SYSTEM

### 5.1 Wanted Level Mechanics
- **Levels:** 5-star system (GTA-inspired)
  - ⭐ (1-Star): Local police response
  - ⭐⭐ (2-Star): Multiple police units
  - ⭐⭐⭐ (3-Star): SWAT team deployment
  - ⭐⭐⭐⭐ (4-Star): FBI/Federal agents
  - ⭐⭐⭐⭐⭐ (5-Star): Military intervention, helicopters
- **Escalation:** Level increases with continued criminal activity
- **Time Decay:** Wanted level decreases while avoiding police
- **Total Evasion:** 15 minutes clean breaks wanted level completely

### 5.2 Evasion Mechanics
- **Line of Sight:** Police lose track if you escape visual range
- **Hiding:** Perfect cover breaks pursuit immediately
- **Disguise:** Changing clothes reduces detection
- **Vehicle Swap:** Switching vehicles resets police tracking
- **Wanted Bypass:** Some activities (paying bribes) reduce wanted level

### 5.3 Police Behavior
- **Patrol Routes:** Random patrol patterns through city
- **Response Time:** Faster response in populated areas
- **Persistence:** Officers pursue across multiple islands
- **Roadblocks:** Police setup barriers on major roads at high wanted levels
- **Helicopter Pursuit:** Choppers deployed at 4+ wanted stars
- **Communication:** Officers call for backup when engaging player

---

## 6. PROPERTY SYSTEM

### 6.1 Property Types
- **Mansions:** Luxury estates, safe houses ($500k-$5M)
- **Apartments:** Mid-range residences ($50k-$300k)
- **Penthouses:** High-security luxury ($2M-$10M)
- **Warehouses:** Storage and business operations ($100k-$500k)
- **Nightclubs:** Income generation and social hubs ($400k-$2M)
- **Safehouses:** Off-the-grid hideouts ($200k-$800k)

### 6.2 Property Ownership Mechanics
- **Purchase:** Find properties on map, initiate purchase through broker
- **Customization:** Modify interior and exterior
- **Security:** Upgrade locks, cameras, guards
- **Maintenance:** Monthly costs for upkeep (1-5% property value)
- **Decoration:** Furniture, art, lighting customization
- **Storage:** Vehicle garages, weapon lockers
- **Income:** Passive income from properties
- **Robbery Risk:** Properties can be robbed by rivals (insurance available)

### 6.3 Property Upgrades
- **Armor:** Increased structural durability (reduces damage from attacks)
- **Security System:** Automated defenses (turrets, cameras, alarms)
- **Safes:** Store valuables and documents
- **Workshop:** Vehicle modification and repair facility
- **Laboratory:** Craft advanced items and upgrades
- **Armory:** Weapon storage with fast access
- **Living Quarters:** Improved rest facilities (faster healing)
- **Communications:** Advanced radio and surveillance equipment

### 6.4 Property Income
- **Base Income:** $100-$5,000 per in-game day
- **Business Type:** Income varies by property category
- **Upgrades:** Improvements increase income +10-50%
- **Location:** Prime locations generate more revenue
- **Security:** Stolen goods reduce income temporarily
- **Management:** Active businesses require management missions

---

## 7. VEHICLE SYSTEM

### 7.1 Vehicle Categories

#### **Civilian Vehicles**
- Sports Cars: High speed, low stability
- Sedans: Balanced, good speed
- SUVs: Higher armor, slower
- Trucks: Cargo capacity, slow
- Vans: Passenger transport
- Motorcycles: Extreme speed, no protection
- Bicycles: Silent, no damage protection

#### **Commercial Vehicles**
- Buses: Large passenger capacity
- Delivery Trucks: Cargo transport
- Excavators/Construction: Destructive capability
- Forklifts: Industrial material movement
- Tanker Trucks: Hazardous cargo

#### **Special Vehicles**
- Armored Vehicles: Military-grade protection
- Hovercraft: Water and land capability
- Submarines: Underwater exploration
- Planes: Air travel, skydiving capable
- Helicopters: Vertical takeoff, fast travel
- Boats: Water navigation
- Tanks (Military Mode): Heavy firepower

### 7.2 Vehicle Mechanics
- **Durability:** Damage reduces visual and structural integrity
- **Performance:** Wear affects speed and handling
- **Fuel System:** Vehicles consume fuel, refuel at stations
- **Customization:** Paint, wheels, suspension, engine upgrades
- **Armor:** Add plating for protection
- **Weapons:** Mount weapons on vehicles
- **Insurance:** Recover destroyed vehicles at insurance fees
- **Tracking:** Vehicles can be tracked if equipped with tracker

### 7.3 Vehicle Controls
- **Manual Transmission:** Option for realistic gear shifting
- **Handbrake:** Drifting and tight turning
- **Acceleration Ramping:** Smooth acceleration to prevent wheel spin
- **Weight Physics:** Overloaded vehicles handle differently
- **Window Control:** Open/close windows independently
- **Lights & Signals:** Turn signals, headlights, emergency lights
- **Horn:** Audible notifications
- **Radio:** In-vehicle audio system with multiple stations

---

## 8. HEIST SYSTEM (MAJOR FEATURE)

### 8.1 Heist Planning Phase
- **Intelligence Gathering:** Scout locations, identify guards, find entry points
- **Team Selection:** Choose crew members with specific skills
- **Equipment Loadout:** Select tools, weapons, vehicles
- **Approach Planning:** Choose methodology (stealth, speed, force)
- **Backup Plan:** Prepare alternative exit routes
- **Time Commitment:** 30-45 minutes planning per heist

### 8.2 Heist Execution Phase
- **Real-Time Gameplay:** Execute plan during live gameplay session
- **Complications:** Unexpected events force improvisation
- **Multiple Approaches:** Different routes and strategies possible
- **Stealth/Combat:** Options to proceed silently or through combat
- **Time Limits:** Some objectives have time pressure
- **Objective Variety:** Hacking, theft, escort, destruction, theft

### 8.3 Heist Reward System
- **Base Payout:** $500k-$10M per heist
- **Difficulty Modifier:** Higher difficulty increases rewards
- **Performance Bonus:** Bonuses for perfect execution
- **Skill Challenges:** Optional objectives for extra money
- **Crew Cuts:** Split rewards with crew members
- **Reputation:** Successfully complete heists to build reputation

### 8.4 Heist Types

#### **Bank Heist**
- Objective: Steal cash from vault
- Guards: Heavy security, multiple patrols
- Complexity: High (20-40% chance of complications)
- Reward: $2M-$5M

#### **Casino Heist**
- Objective: Steal artwork and valuables
- Security: Advanced electronics and guards
- Complexity: Very High (40-60% complications)
- Reward: $3M-$8M

#### **Cargo Theft**
- Objective: Steal shipping containers
- Security: Dock security and hired mercenaries
- Complexity: Medium (15-30% complications)
- Reward: $1M-$3M

#### **Mansion Robbery**
- Objective: Steal jewelry and valuables
- Security: Alarms and guards
- Complexity: Medium (20-35% complications)
- Reward: $800k-$2M

#### **Government Facility Raid**
- Objective: Steal classified documents
- Security: Military-grade security
- Complexity: Extreme (60-80% complications)
- Reward: $5M-$12M

#### **Diamond Exchange**
- Objective: Intercept diamond shipment
- Security: Private security and police
- Complexity: High (30-50% complications)
- Reward: $4M-$9M

---

## 9. REPUTATION SYSTEM

### 9.1 Criminal Reputation
- **Respect Points:** Earned through criminal activities
- **Reputation Levels:** Street Thug → Gang Leader → Crime Boss → Criminal Empire
- **Effects:**
  - Lower prices from criminal vendors
  - Access to exclusive missions
  - NPC deference and fear
  - Territory control options

### 9.2 Military Reputation
- **Rank Progression:** Recruit → Field Marshal
- **Effects:**
  - Military equipment unlocks
  - Vehicle access
  - Special mission opportunities
  - Command authority increases

### 9.3 Faction Reputation
- **Gang Factions:** 5 distinct criminal organizations
- **Military Factions:** Different military branches/units
- **Law Enforcement:** Police/FBI/Federal relations
- **Business Factions:** Corporate and legitimate business
- **Effects:**
  - Affects mission availability
  - Changes NPC reactions
  - Unlocks faction-specific perks
  - Enables faction warfare participation

### 9.4 Wanted/Notoriety
- **Criminal Notoriety:** Affects police response intensity
- **Gang Territory:** Control percentage of city
- **Bounty System:** Bounties placed on player
- **Rival Competition:** Other criminals compete for same objectives

---

## 10. SKILL SYSTEM

### 10.1 Character Skill Trees

#### **Combat Skills**
- **Marksmanship:** Improves accuracy, reload speed (+1% per level, max 50)
- **Melee Combat:** Increases melee damage and takedown speed
- **Explosives:** More damage from explosives, larger blast radius
- **Driving:** Vehicle handling improvement, stunt bonuses
- **Piloting:** Aircraft handling, weapon accuracy in air

#### **Criminal Skills**
- **Hacking:** Bypass electronic locks and security
- **Lockpicking:** Open physical locks faster
- **Stealth:** Reduced detection radius, quieter movement
- **Persuasion:** Dialogue options to avoid combat
- **Safecracking:** Open safes without explosives

#### **Business Skills**
- **Management:** Passive income increases
- **Trading:** Better prices buying/selling goods
- **Investing:** Stock market return improvements
- **Contract Negotiation:** Better payment terms
- **Team Leadership:** Crew effectiveness increases

#### **Survival Skills**
- **First Aid:** Healing faster, increased health
- **Swimming:** Underwater breath capacity
- **Climbing:** Faster climbing, less stamina drain
- **Vehicle Repair:** Fix vehicles in field
- **Navigation:** Better map awareness, faster travel

### 10.2 Skill Advancement
- **Experience:** Leveling occurs through activity use
- **Skill Books:** Items to boost skill training
- **Trainers:** Pay NPCs to teach skills faster
- **Practice:** Repeated use increases skill
- **Level Cap:** Each skill maxes at level 100

### 10.3 Skill Effects
- **Passive Bonuses:** Permanent improvements from skills
- **Active Abilities:** Skills unlock special moves
- **Synergies:** Combining skills creates advantages
- **Diminishing Returns:** 1st point = 5% bonus, eventually = 0.1% bonus
- **Skill Respec:** Limited respecs allow changing focus

---

## 11. ECONOMY & CURRENCY SYSTEM

### 11.1 Income Sources

#### **Heists**
- One-time major income events ($500k-$12M)
- Risk-reward based on difficulty
- Crew cuts reduce personal income

#### **Criminal Activities**
- **Drug Dealing:** Steady income, police heat ($10k-$50k per run)
- **Robbery:** Quick cash, variable rewards ($5k-$50k)
- **Extortion:** Recurring income from businesses ($5k-$20k daily)
- **Theft Rings:** Organized car theft operations ($15k-$40k per car)
- **Counterfeiting:** Slow income, high risk ($50k-$100k daily if successful)

#### **Legitimate Business**
- **Nightclub Ownership:** Passive income ($10k-$30k daily)
- **Arcade Operation:** Gaming revenue ($5k-$15k daily)
- **Stock Investments:** Variable returns (5-20% monthly)
- **Property Rental:** Lease properties to NPCs ($5k-$15k monthly per property)

#### **Employment**
- **Taxi Service:** $3-5 per fare
- **Bounty Hunting:** $5k-$50k per target
- **Delivery Jobs:** $500-$5k per delivery
- **Security Work:** $10k-$50k per assignment

#### **Military Operations**
- **Combat Pay:** $500-3000 per match
- **Mission Bonuses:** Objective completion rewards
- **Rank Progression:** Steady income as rank increases

### 11.2 Expenses

#### **Basic Expenses**
- **Property Maintenance:** $1k-$50k monthly per property
- **Vehicle Fuel:** $1-5 per mile traveled
- **Vehicle Insurance:** $5k-$100k monthly per vehicle
- **Weapons Ammo:** $50-$500 per magazine

#### **Criminal Costs**
- **Crew Payment:** Percentage of heist earnings
- **Police Bribes:** $1k-$50k per wanted level reduction
- **Bail:** $10k-$100k if arrested
- **Lawyer Fees:** $5k-$20k if convicted

#### **Lifestyle Costs**
- **Clothing:** $100-$10k per item
- **Food & Drink:** $10-$100 per meal
- **Entertainment:** $500-$5k per activity
- **Customization:** $1k-$100k per vehicle modification

### 11.3 Money Management
- **Cash On Hand:** Limited carrying capacity (prevents unrealistic amounts)
- **Bank Account:** Safe storage of large amounts
- **Investment Portfolio:** Stock holdings and mutual funds
- **Property Assets:** Real estate holdings tracked separately
- **Checks:** Can write checks for large purchases (banking feature)

---

## 12. CHARACTER CUSTOMIZATION

### 12.1 Appearance System
- **Gender:** Male or Female
- **Body Type:** Slim, Average, Muscular (affects speed and strength)
- **Ethnicity:** 10+ options representing diverse appearances
- **Face:** Extensive customization sliders
- **Hairstyles:** 50+ unique hairstyles
- **Hair Color:** Full color spectrum
- **Facial Hair:** Various beard and mustache options
- **Scars & Tattoos:** 200+ unique options
- **Age:** Apparent age affects NPC reactions

### 12.2 Clothing System
- **Tops:** Shirts, jackets, armor
- **Bottoms:** Pants, shorts, cargo
- **Footwear:** Shoes, boots, sneakers
- **Accessories:** Watches, rings, belts, chains
- **Outfits:** Save custom outfit combinations
- **Faction Clothing:** Special outfits for criminal organizations
- **Seasonal Wear:** Winter/summer clothing affects temperature
- **Damaged Clothing:** Clothing degrades during combat

### 12.3 Cosmetic Customization
- **Jewelry:** Gold chains, expensive watches
- **Tattoo Customization:** Placement and size options
- **Scar Options:** Visible battle scars
- **Piercings:** Various piercing styles
- **Makeup:** Eye shadow, lipstick options
- **Nail Polish:** Hand customization
- **Glasses & Eyewear:** 50+ styles

---

## 13. MULTIPLAYER FEATURES

### 13.1 Cooperative Gameplay
- **Heist Multiplayer:** Up to 4 players per heist
- **Crew Operations:** Team-based criminal activities
- **Free Roam:** Open world exploration with 4-8 players
- **Shared Properties:** Players can co-own businesses
- **Cooperative Missions:** Structured team objectives

### 13.2 Competitive Gameplay
- **PvP Arenas:** Designated combat zones for fighting
- **Territory Wars:** Faction-based territorial control
- **Racing:** Vehicle racing competitions
- **Bounty Hunting:** Players hunt each other for rewards
- **Deathmatch:** Combat-focused competitive modes

### 13.3 Social Features
- **Crew System:** Join persistent crews with progression
- **Crew Hideout:** Customizable crew headquarters
- **Message System:** In-game messaging
- **Friend List:** Track online friends
- **Clubs:** Player-created communities
- **Events:** Scheduled activities and competitions

---

## 14. PROGRESSION MECHANICS

### 14.1 Level Progression (Civilian Campaign)
- **Total Levels:** 1-100
- **XP Sources:** Missions, combat, exploration, activities
- **Level Bonuses:** Stat increases, skill points, unlock items
- **Prestige Mode:** Optional reset for cosmetic rewards

### 14.2 Military Rank Progression
- **Total Ranks:** 1-20 (Recruit to Field Marshal)
- **Military XP:** Earned in military mode only
- **Rank Perks:** Stat bonuses, equipment unlocks
- **Seasonal Rankings:** Optional separate seasonal ladder

### 14.3 Mastery Systems
- **Weapon Mastery:** Unlock attachments through use
- **Vehicle Mastery:** Unlock skins and upgrades
- **Location Mastery:** Complete challenges in specific areas
- **Activity Mastery:** Become expert in specific gameplay types
- **Achievement Milestones:** Badges for accomplishments

---

## 15. DIFFICULTY & ADAPTIVE SYSTEMS

### 15.1 Difficulty Modes
- **Easy:** 50% more health for player, less enemy damage, fewer resources needed
- **Normal:** Balanced gameplay (recommended)
- **Hard:** Player takes increased damage, enemies smarter
- **Extreme:** Permadeath mode, no regeneration, single-hit headshots
- **Custom:** Create custom difficulty configuration

### 15.2 Adaptive Difficulty
- **Dynamic Scaling:** Difficulty adjusts based on player performance
- **Rubber Banding:** Catch-up mechanics in races
- **AI Adaptation:** Enemies learn player tactics
- **Resource Scarcity:** Based on player skill, resources become scarcer
- **Time Pressure:** Difficulty adds time constraints automatically

---

## CONCLUSION

The mechanics and systems of "The Great War of Land" work in concert to provide deep, engaging gameplay with meaningful player choice, progression, and consequence. From intimate stealth operations to large-scale military warfare, these systems ensure players always have options and reasons to engage with the world.


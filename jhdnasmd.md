`##########################################################################################
# Challenges
# Rewards and required items have to be described using Bukkit Materials
# and be exactly correct
# Do not use Type Id's - they will not work
# Challenges can be one of three types - inventory, island or level.
# inventory - means the player must have the items on them
# island - means the items have to be on the island and within 10 blocks of the player
#          entities are also supported, e.g., COW.
# level - means the island level has to be equal or over this amount
# Challenges can be repeatable only if they are inventory challenges
# permissions can be given as a reward
#
# Reward Commands - commands can be run when a challenge is completed and repeated
# Commands are:
#    rewardcommands:
#      - command1
#      - command2
#    repeatrewardcommands:
#      - command1
#      - command2     
# The commands are listed and run in order. Do not put a / in front of the command.
# The token [player] will be replaced with the player's name.
# Example:
#    rewardcommands:
#      - pex promote [player]
#      - heal [player]
#      - warp winner_circle [player]
# If a command fails, it will be noted in the console.
#
# The format for POTIONS is as follows:
#
# Format POTION:NAME:<LEVEL>:<EXTENDED/NOTEXTENDED>:<SPLASH/NOSPLASH>:QTY
# LEVEL, EXTENDED and SPLASH are optional. If they are left blank, any is acceptable
# LEVEL is a number, normally 1 or 2
# Examples:
# POTION:STRENGTH:1:EXTENDED:SPLASH:1
# POTION:JUMP:2:NOTEXTENDED:NOSPLASH:1
# POTION:WEAKNESS::::1   -  any weakness potion
#
# Valid potion names are:
# WATER, REGEN, SPEED, FIRE_RESISTANCE, POISON, INSTANT_HEAL, NIGHT_VISION, WEAKNESS,
# STRENGTH, SLOWNESS, JUMP, INSTANT_DAMAGE, WATER_BREATHING, INVISIBILITY
#
# Reseting islands and challenges - usually challenges are reset when a player resets
# their island (see resetchallenges in config.yml). You can stop some challenges from
# being reset by using resetallowed:false in the challenge.
##########################################################################################

challenges:
  # Challenge levels - list as many as you like. If a challenge's level is '' it can
  # be done anytime.
  levels: 'Easy Medium Hard Advanced Master Legendary'
   
  # The number of undone tasks that can be left on a level before unlocking next level
  waiveramount: 1

  # This section determines what happens when a player unlocks a new level
  # The subname should correspond to the levels listed above
  # Note that there is no section for the first level as it is automatically unlocked
  levelUnlock:
    Medium:
      # What additional message to send player
      message: 'Congratulations - you unlocked the &9Competent level!'
      rewardDesc: 'A diamond!'
      itemReward: 'DIAMOND:1'
      moneyReward: 100
      expReward: 100
      # List permissions separated by spaces
      permissionReward: ''
      # Commands to run on this player. Use [player] for their name.
      commands:
      #- kit tools [player]
      #- some other command
    Hard:
      # What additional message to send player
      message: 'Congratulations - you unlocked the &aExpert level!'
      rewardDesc: '3 diamonds!'
      itemReward: 'DIAMOND:3'
      moneyReward: 100
      expReward: 100
      permissionReward: ''
      # Commands to run on this player. Use [player] for their name.
      commands:
      #- kit tools [player]
      #- some other command
    Advanced:
      # What additional message to send player
      message: 'Congratulations - you unlocked the &bAdvanced level!'
      rewardDesc: '5 diamonds!'
      itemReward: 'DIAMOND:5'
      moneyReward: 100
      expReward: 100
      permissionReward: ''
      # Commands to run on this player. Use [player] for their name.
      commands:
      #- kit tools [player]
      #- some other command
    Master:
      # What additional message to send player
      message: 'Congratulations - you unlocked the &dElite level!'
      rewardDesc: '7 diamonds!'
      itemReward: 'DIAMOND:7'
      moneyReward: 100
      expReward: 100
      permissionReward: ''
      # Commands to run on this player. Use [player] for their name.
      commands:
      #- kit tools [player]
      #- some other command
    Legendary:
      # What additional message to send player
      message: 'Congratulations - you unlocked the &dElite level!'
      rewardDesc: '7 diamonds!'
      itemReward: 'DIAMOND:7'
      moneyReward: 100
      expReward: 100
      permissionReward: ''
      # Commands to run on this player. Use [player] for their name.
      commands:
      #- kit tools [player]
      #- some other command
   
  # Challenge list
  # Challenge names must be in lowercase.
  challengeList:
    glassmaker:
      friendlyname: 'Glass Maker'
      description: 'Create 1 block of glass'
      icon: GLASS
      level: 'Easy'
      type: inventory
      requiredItems: 'GLASS:1'
      # You can require the player has a certain amount of money for inventory challenges.
      # Remember to mention it in the description!
      # If takeItems is true, the money will be removed, so you may want to give it
      # back in the reward.
      #requiredMoney: 10
      takeItems: true
      itemReward: 'ICE:1'
      rewardText: '1 block of ice'
      #rewardcommands:
      #- kit tools [player]
      moneyReward: 10
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'ICE:1'
      repeatRewardText: '1 block of ice'
      repeatMoneyReward: 5
      repeatExpReward: 10
      #repeatrewardcommands:
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
      # Allow this challenge to reset when the player resets their island
      # Default is true. Set to false to keep this challenge completed.
      # Admins can always reset challenges even if this is set to false.
      resetallowed: true
    breadmaker:
      friendlyname: 'Bread Maker'
      description: 'Bake 21 loaves of bread'
      icon: BREAD
      level: 'Easy'
      type: inventory
      requiredItems: 'BREAD:21'
      takeItems: true
      itemReward: 'DIRT:5'
      rewardText: '5 dirt'
      moneyReward: 10
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'DIRT:1'
      repeatRewardText: '1 dirt'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    dyemaker:
      friendlyname: 'Dye Maker'
      description: 'Craft 32 cactus green dyes'
      icon: INK_SACK:2
      level: 'Easy'
      type: inventory
      requiredItems: 'INK_SACK:2:32'
      takeItems: true
      itemReward: 'SAPLING:0:2 SAPLING:1:2 SAPLING:2:2 SAPLING:3:2'
      rewardText: '2 oak, 2 birch, 2 jungle and 2 spruce saplings'
      moneyReward: 10
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'SAPLING:0:1 SAPLING:1:1 SAPLING:2:1 SAPLING:3:1 SAPLING:4:1 SAPLING:5:1'
      repeatRewardText: '1 of each kind of sapling'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    papermaker:
      friendlyname: 'Paper Maker'
      description: 'Create 21 pages of paper'
      icon: PAPER
      level: 'Easy'
      type: inventory
      requiredItems: 'PAPER:21'
      takeItems: true
      itemReward: 'DIRT:5 CLAY:15'
      rewardText: '5 dirt and 15 clay blocks'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'CLAY:2'
      repeatRewardText: '2 clay blocks'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    cobblemaker:
      friendlyname: 'Cobble Maker'
      description: 'Create a cobblestone generator and mine 64 cobblestone.'
      icon: COBBLESTONE
      level: 'Easy'
      type: inventory
      requiredItems: 'COBBLESTONE:64'
      takeItems: true
      itemReward: 'LEATHER:4'
      permissionReward: ''
      rewardText: '4 leather - boots or a book perhaps?'
      moneyReward: 10
      expReward: 30
      repeatable: true
      repeatItemReward: 'LEATHER:1'
      repeatRewardText: '1 leather'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    cactusfarmer:
      friendlyname: 'Cactus Farmer'
      description: 'Create a cactus farm and harvest 64 cacti.'
      icon: CACTUS
      level: 'Easy'
      type: inventory
      requiredItems: 'CACTUS:64'
      takeItems: true
      itemReward: 'SAND:10'
      permissionReward: ''
      rewardText: '10 sand'
      moneyReward: 15
      expReward: 30
      repeatable: true
      repeatItemReward: 'SAND:1'
      repeatRewardText: '1 sand'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    seedbank:
      friendlyname: 'Seedbank'
      description: 'Collect 64 melon seeds, 64 pumpkin seeds and 64 wheat seeds'
      icon: PUMPKIN_SEEDS
      level: 'Easy'
      type: inventory
      requiredItems: 'MELON_SEEDS:64 PUMPKIN_SEEDS:64 SEEDS:64'
      takeItems: true
      itemReward: 'DIRT:5 VINE:20'
      rewardText: '5 dirt blocks and 20 vines'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'DIRT:2 VINE:20'
      repeatRewardText: '2 dirt blocks and 5 vines'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    apple:
      friendlyname: 'Apple Grower'
      description: 'Get 3 apples
      icon: APPLE
      level: 'Easy'
      type: inventory
      requiredItems: 'APPLE:3'
      takeItems: true
      itemReward: 'CLAYBLOCK:3'
      rewardText: '3 clay blocks'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'CLAYBLOCK:1'
      repeatRewardText: '1 clay block'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    builder:
      friendlyname: 'Builder'
      description: 'Reach island level 10 (/[label] level).'
      icon: WOOD
      level: 'Easy'
      type: level
      requiredItems: 10
      takeItems: false
      itemReward: 'IRON_PICKAXE:1 DIRT:5 SPONGE:1'
      rewardText: '1 iron pickaxe, 5 dirt and a Sponge'
      moneyReward: 50
      expReward: 50
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    grinder:
      description: 'Kill monsters and collect 64 rotten flesh, 32 skeleton bones, 32 string, 32 arrows, 16 gunpowder, 5 spider eyes'
      icon: BONE
      level: 'Medium'
      type: inventory
      requiredItems: 'ROTTEN_FLESH:64 STRING:32 SULPHUR:16 ARROW:32 BONE:32 SPIDER_EYE:5'
      takeItems: true
      itemReward: 'REDSTONE:16 IRON_ORE:5 FLINT:1 POTION:WATER_BREATHING:1 POTION:NIGHT_VISION:1'
      rewardText: '16 redstone dust, 1 flint, 1 water breathing potion, 1 night vision potion and 5 iron(ore)'
      moneyReward: 75
      expReward: 75
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'REDSTONE:2 IRON_ORE:1 FLINT:1 POTION:WATER_BREATHING:1'
      repeatRewardText: '2 redstone dust, 1 flint, 1 water breathing potion and 1 iron(ore)'
      repeatMoneyReward: 15
      repeatExpReward: 15
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    farmer:
      description: 'Harvest 64 units of the following: wheat, sugar, melon, carrots, potatoes, pumpkin'
      icon: WHEAT
      level: 'Medium'
      type: inventory
      requiredItems: 'WHEAT:64 SUGAR:64 MELON:64 CARROT_ITEM:64 POTATO_ITEM:64 PUMPKIN:64'
      takeItems: true
      itemReward: 'REDSTONE:16 INK_SACK:3:1 MONSTER_EGG:90:1 MONSTER_EGG:92:1 MONSTER_EGG:93:1'
      rewardText: '16 redstone dust, 1 cocoa bean, 1 spawn egg(chicken,cow,pig)'
      moneyReward: 75
      expReward: 75
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'INK_SACK:3:1 MONSTER_EGG:90:1 MONSTER_EGG:92:1 MONSTER_EGG:93:1'
      repeatRewardText: '1 cocoa bean, 1 spawn egg(chicken,cow,pig)'
      repeatMoneyReward: 20
      repeatExpReward: 20
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    angler:
      friendlyname: 'Angler'
      description: 'Catch and cook 10 standard fish (no salmon)'
      icon: COOKED_FISH
      level: 'Medium'
      type: inventory
      requiredItems: 'COOKED_FISH:10'
      takeItems: true
      itemReward: 'REDSTONE:16 IRON_ORE:5 INK_SACK:5'
      rewardText: '16 redstone dust, 5 inksacs, 5 iron (ore)'
      moneyReward: 75
      expReward: 75
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'REDSTONE:2 IRON_ORE:1 INK_SACK:1'
      repeatRewardText: '2 redstone dust, 1 inksac, 1 iron (ore)'
      repeatMoneyReward: 15
      repeatExpReward: 15
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    treecutter:
      friendlyname: 'Treecutter'
      description: 'Create a tree farm and collect 16 oak, birch, jungle, and spruce logs'
      icon: LOG
      level: 'Medium'
      type: inventory
      requiredItems: 'LOG:0:16 LOG:1:16 LOG:2:16 LOG:3:16'
      takeItems: true
      itemReward: 'REDSTONE:16 IRON_ORE:5 MONSTER_EGG:95:1'
      rewardText: '16 redstone dust, 5 iron (ore), 1 wolf spawn egg'
      moneyReward: 75
      expReward: 75
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'REDSTONE:2 IRON_ORE:1'
      repeatRewardText: '2 redstone dust, 1 iron (ore)'
      repeatMoneyReward: 15
      repeatExpReward: 15
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    cookiemaker:
      friendlyname: 'Cookie Maker'
      description: 'Make 128 cookies and a bucket of milk'
      icon: COOKIE
      level: 'Medium'
      type: inventory
      requiredItems: 'MILK_BUCKET:1 COOKIE:128'
      takeItems: true
      itemReward: 'REDSTONE:16 IRON_ORE:5'
      rewardText: '16 redstone dust, 5 iron (ore)'
      moneyReward: 75
      expReward: 75
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'REDSTONE:2 IRON_ORE:1'
      repeatRewardText: '2 redstone dust, 1 iron (ore)'
      repeatMoneyReward: 15
      repeatExpReward: 15
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    stewmaker:
      friendlyname: 'Stew Maker'
      description: 'Cook up 18 bowls of mushroom stew'
      icon: MUSHROOM_SOUP
      level: 'Medium'
      type: inventory
      requiredItems: 'MUSHROOM_SOUP:18'
      takeItems: true
      itemReward: 'MYCEL:2'
      rewardText: '2 mycelium blocks'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'MYCEL:1'
      repeatRewardText: '1 mycelium block'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    poison:
      friendlyname: 'Poisonous Potatos'
      description: 'Get 16 poisonous potatos'
      icon: POISONOUS_POTATO
      level: 'Easy'
      type: inventory
      requiredItems: 'POISONOUS_POTATO:16'
      takeItems: true
      itemReward: 'MOSSY_COBBLE:3'
      rewardText: '3 mossy cobblestone'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'MOSSY_COBBLE:1'
      repeatRewardText: '1 mossy cobblestone'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    craftsman:
      friendlyname: 'Craftsman'
      description: 'Reach island level 75 (/[label] level).'
      icon: IRON_BLOCK
      level: 'Medium'
      type: level
      requiredItems: 75
      takeItems: false
      itemReward: 'OBSIDIAN:10'
      rewardText: '10 obsidian blocks'
      moneyReward: 50
      expReward: 50
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    homestead:
      friendlyname: 'Homestead'
      description: 'Build a house that contains at least 1 wooden door, bed, bookshelf, crafting table, furnace, glass-block window, and torch.'
      icon: BED
      level: 'Medium'
      type: island
      requiredItems: 'BED_BLOCK:1 WORKBENCH:1 GLASS:1 WOODEN_DOOR:1 FURNACE:1 BOOKSHELF:1 TORCH:1'
      # Search radius - the number of blocks that will be searched around the player
      # Minimum 10, which searches from -10 to +10 blocks around the player in x,y,z
      # Max is 50 because big searches cause lag
      searchRadius: 10
      takeItems: false
      itemReward: 'JUKEBOX:1 RECORD_12:1 LAPIS_BLOCK:10'
      rewardText: '1 jukebox, 1 music disk, 10 lapis lazuli blocks'
      moneyReward: 100
      expReward: 100
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    nether:
      friendlyname: 'Nether'
      description: 'Build a nether portal on your island and activate it.'
      icon: NETHERRACK
      level: 'Hard'
      type: island
      requiredItems: 'OBSIDIAN:10 PORTAL:1'
      takeItems: false
      itemReward: 'DIAMOND_SWORD:1'
      rewardText: '1 diamond sword'
      moneyReward: 100
      expReward: 100
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    enderpearls:
      friendlyname: 'Enderpearls'
      description: 'Collect 15 enderpearls from endermen'
      icon: ENDER_PEARL
      level: 'Hard'
      type: inventory
      requiredItems: 'ENDER_PEARL:15'
      takeItems: true
      itemReward: 'GOLD_INGOT:5 BLAZE_ROD:1'
      rewardText: '5 gold ingots and 1 blaze rod'
      moneyReward: 50
      expReward: 100
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'GOLD_INGOT:1 BLAZE_ROD:1'
      repeatRewardText: '1 gold ingot and 1 blaze rod'
      repeatMoneyReward: 15
      repeatExpReward: 15
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    slimeballfarmer:
      friendlyname: 'Slimeball Farmer'
      description: 'Collect 40 slimeballs from slimes'
      icon: SLIME_BALL
      level: 'Hard'
      type: inventory
      requiredItems: 'SLIME_BALL:40'
      takeItems: true
      itemReward: 'GOLD_INGOT:5 IRON_ORE:5'
      rewardText: '5 gold ingots and 5 blocks of iron ore'
      moneyReward: 50
      expReward: 100
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'REDSTONE:8'
      repeatRewardText: '8 redstone dust'
      repeatMoneyReward: 15
      repeatExpReward: 15
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    baker:
      friendlyname: 'Baker'
      description: 'Bake 5 cakes and 5 pumpkin pies'
      icon: CAKE
      level: 'Hard'
      type: inventory
      requiredItems: 'CAKE:5 PUMPKIN_PIE:5'
      takeItems: true
      itemReward: 'GOLD_INGOT:5 DIAMOND:1'
      rewardText: '5 gold ingots and 1 diamond'
      moneyReward: 50
      expReward: 100
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'IRON_ORE:1'
      repeatRewardText: '1 iron (ore)'
      repeatMoneyReward: 15
      repeatExpReward: 15
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    pioneer:
      friendlyname: 'Pioneer'
      description: 'Make 1 map and use it, a compass, a clock and collect 64 netherrack, 16 soulsand, and 1 ghast tear'
      icon: MAP
      level: 'Hard'
      type: inventory
      requiredItems: 'NETHERRACK:64 SOUL_SAND:16 GHAST_TEAR:1 MAP:1 COMPASS:1 WATCH:1'
      takeItems: true
      itemReward: 'POWERED_RAIL:32 RAILS:256 DIAMOND:1 MONSTER_EGG:98:1'
      rewardText: '256 rails, 32 powered rails, 1 ocelot spawn egg, 1 diamond'
      moneyReward: 100
      expReward: 100
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'IRON_ORE:1'
      repeatRewardText: '1 iron (ore)'
      repeatMoneyReward: 20
      repeatExpReward: 20
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    eggfarmer:
      friendlyname: 'Egg Farmer'
      description: 'Gather 16 eggs'
      icon: EGG
      level: 'Hard'
      type: inventory
      requiredItems: 'EGG:16'
      takeItems: true
      itemReward: 'SPONGE:3'
      rewardText: '1 sponge'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'SPONGE:1'
      repeatRewardText: '1 sponge'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    enderchest:
      friendlyname: 'Enderchest'
      description: 'Have an enderchest near you'
      icon: ENDERCHEST
      level: 'Hard'
      searchRadius: 10
      type: island
      requiredItems: 'ENDERCHEST:1'
      takeItems: false
      itemReward: 'DIAMOND:3'
      rewardText: '3 diamonds'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: false
      repeatItemReward: 'SPONGE:1'
      repeatRewardText: '1 sponge'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    saddle:
      friendlyname: 'Saddle'
      description: 'Collect 1 saddle'
      icon: SADDLE:1
      level: 'Hard'
      type: inventory
      requiredItems: 'SADDLE:1'
      takeItems: true
      itemReward: 'COBBLESTONE:64'
      rewardText: '64 cobblestone'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: false
      repeatItemReward: 'SPONGE:1'
      repeatRewardText: '1 sponge'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    mason:
      friendlyname: 'Mason'
      description: 'Reach island level 150 (/[label] level).'
      icon: GOLD_BLOCK
      level: 'Hard'
      type: level
      requiredItems: 150
      takeItems: false
      itemReward: 'DIAMOND:1 DIRT:20 GOLD_BLOCK:2'
      rewardText: '1 diamond, 20 dirt, and 2 gold blocks'
      moneyReward: 150
      expReward: 150
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    obiminer:
      friendlyname: 'Obsidian Miner'
      description: 'Mine 16 obsidian'
      icon: OBSIDIAN
      level: 'Advanced'
      type: inventory
      requiredItems: 'OBSIDIAN:16'
      takeItems: true
      itemReward: 'DIAMOND:5'
      rewardText: '5 diamonds'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'DIAMOND:1'
      repeatRewardText: '1 diamond'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    weirdcow:
      friendlyname: 'Weird Cow'
      description: 'Have a mooshroom near you'
      icon: RED_MUSHROOM
      level: 'Advanced'
      type: island
      requiredItems: 'MUSHROOM_COW:1'
      takeItems: true
      itemReward: 'GOLDEN_APPLE:3'
      rewardText: '3 golden apples'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: false
      repeatItemReward: 'MYCEL:1'
      repeatRewardText: '1 mycelium block'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    cowboy:
      friendlyname: 'Cowboy'
      description: 'Have a horse near you'
      icon: SADDLE:1
      level: 'Advanced'
      type: island
      requiredItems: 'HORSE:1'
      takeItems: true
      itemReward: 'SADDLE:1 NAMETAG:1 IRON_HORSE_ARMOR:1'
      rewardText: '1 saddle, 1 nametag, 1 iron horse armor'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: false
      repeatItemReward: 'MYCEL:1'
      repeatRewardText: '1 mycelium block'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    underthesea:
      friendlyname: 'Under The Sea'
      description: 'Get 1 sponge, 3 clownfish, and 3 pufferfish'
      icon: PRISMARINE:1
      level: 'Advanced'
      type: inventory
      requiredItems: 'SPONGE:1 FISH:2:3 FISH :3:3'
      takeItems: true
      itemReward: 'PRISMARINE:16 PRISMARINE:1:16 PRISMARINE:2:16 SEA_LANTERN:16'
      rewardText: '16 prismarine, 16 prismarine bricks, 16 dark prismarine, and 16 sea lanterns'
      moneyReward: 15
      expReward: 30
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'PRISMARINE:3 PRISMARINE:1:3 PRISMARINE:2:3 SEA_LANTERN:3'
      repeatRewardText: '3 prismarine, 3 prismarine bricks, 3 dark prismarine, and 3 sea lanterns'
      repeatMoneyReward: 5
      repeatExpReward: 10
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    enchanter:
      friendlyname: 'Enchanter'
      description: 'Build an enchanting area that contains 1 enchanting table and 8 bookshelfs'
      icon: BOOK
      level: 'Advanced'
      type: island
      requiredItems: 'ENCHANTING_TABLE:1 BOOKSHELF:8'
      # Search radius - the number of blocks that will be searched around the player
      # Minimum 10, which searches from -10 to +10 blocks around the player in x,y,z
      # Max is 50 because big searches cause lag
      searchRadius: 10
      takeItems: false
      itemReward: 'CHAIN_HELMET:1 CHAIN_CHESTPLATE:1 CHAIN_LEGGINGS:1 CHAIN_BOOTS:1'
      rewardText: '1 set of chain armor'
      moneyReward: 100
      expReward: 100
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    culinaryartist:
      friendlyname: 'Culinary Artist'
      description: 'Collect 1 of every kind of cooked or crafted edible food (no raw food, zombie flesh, or super golden apples)'
      icon: GOLDEN_APPLE
      level: 'Advanced'
      type: inventory
      requiredItems: 'BAKED_POTATO:1 BREAD:1 CAKE:1 COOKED_CHICKEN:1 COOKED_FISH:1 GRILLED_PORK:1 COOKIE:1 GOLDEN_APPLE:0:1 GOLDEN_CARROT:1 MUSHROOM_SOUP:1 PUMPKIN_PIE:1 COOKED_BEEF:1'
      # If you are running 1.8 change to this:
      # requiredItems: 'BAKED_POTATO:1 BREAD:1 CAKE:1 COOKED_CHICKEN:1 COOKED_FISH:1 GRILLED_PORK:1 COOKIE:1 GOLDEN_APPLE:0:1 GOLDEN_CARROT:1 MUSHROOM_SOUP:1 PUMPKIN_PIE:1 COOKED_BEEF:1 COOKED_RABBIT:1 RABBIT_STEW:1 COOKED_MUTTON:1'
      takeItems: true
      itemReward: 'GOLD_BLOCK:2 GREEN_RECORD:1 RECORD_3:1 RECORD_5:1 MONSTER_EGG:96:1 EMERALD:5'
      rewardText: '2 gold blocks, 3 music discs, 1 mooshroom spawn egg, and 5 emeralds'
      moneyReward: 200
      expReward: 200
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'GOLD_INGOT:10 MONSTER_EGG:96:1 EMERALD:1'
      repeatRewardText: '10 gold ingots, 1 mooshroom spawn egg, 1 emerald'
      repeatMoneyReward: 20
      repeatExpReward: 20
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    itsaparty:
      friendlyname: "It's a party"
      description: 'Have a party! Invite 4 friends.'
      icon: PUMPKIN_PIE
      level: 'Advanced'
      type: island
      requiredItems: 'PLAYER:5'
      takeItems: false
      itemReward: 'EMERALD:6 PUMPKIN_PIE:6'
      rewardText: '6 Emeralds, 6 pumpkin pies'
      moneyReward: 200
      expReward: 200
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    artisan:
      friendlyname: 'Artisan'
      description: 'Reach island level 300 (/[label] level).'
      icon: DIAMOND_BLOCK
      level: 'Advanced'
      type: level
      requiredItems: 300
      takeItems: false
      itemReward: 'DIAMOND:3 DIRT:30 IRON_BLOCK:5'
      rewardText: '3 diamond, 30 dirt, and 5 iron blocks'
      moneyReward: 150
      expReward: 150
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    shepherd:
      friendlyname: 'Shepherd'
      description: 'Collect 5 of every color of wool'
      icon: WOOL:2
      level: 'Master'
      type: inventory
      requiredItems: 'WOOL:0:5 WOOL:1:5 WOOL:2:5 WOOL:3:5 WOOL:4:5 WOOL:5:5 WOOL:6:5 WOOL:7:5 WOOL:8:5 WOOL:9:5 WOOL:10:5 WOOL:11:5 WOOL:12:5 WOOL:13:5 WOOL:14:5 WOOL:15:5'
      takeItems: true
      itemReward: 'DIAMOND:2 RECORD_7:1 RECORD_8:1 RECORD_6:1 MONSTER_EGG:91:1 EMERALD:5'
      rewardText: '2 diamonds, 5 emeralds, 3 music disks, 1 sheep spawn egg'
      moneyReward: 200
      expReward: 200
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'EMERALD:1 MONSTER_EGG:91:1'
      repeatRewardText: '1 emerald, 1 sheep spawn egg'
      repeatMoneyReward: 20
      repeatExpReward: 20
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    alchemist:
      friendlyname: 'Alchemist'
      description: 'Brew 1 potion of Fire Resistance, Slowness, Swiftness, Healing, Harming, Invisibility, Strength and Regeneration'
      icon: BREWING_STAND_ITEM
      level: 'Master'
      type: inventory
      requiredItems: 'POTION:FIRE_RESISTANCE::::1 POTION:SLOWNESS::::1 POTION:SPEED::::1 POTION:INSTANT_HEAL::::1 POTION:INSTANT_DAMAGE::::1 POTION:INVISIBILITY::::1 POTION:STRENGTH::::1 POTION:REGEN::::1'
      takeItems: true
      itemReward: 'ENCHANTMENT_TABLE:1'
      rewardText: 'Enchantment Table'
      moneyReward: 200
      expReward: 200
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'DIAMOND:1'
      repeatRewardText: '1 diamond'
      repeatMoneyReward: 20
      repeatExpReward: 20
    dj:
      friendlyname: 'DJ'
      description: 'Craft a jukebox and collect all music discs'
      icon: RECORD_5
      level: 'Master'
      type: inventory
      requiredItems: 'GOLD_RECORD:1 GREEN_RECORD:1 RECORD_3:1 RECORD_4:1 RECORD_5:1 RECORD_6:1 RECORD_7:1 RECORD_8:1 RECORD_9:1 RECORD_10:1 RECORD_11:1 RECORD_12:1 JUKEBOX:1'
      takeItems: true
      itemReward: 'DIAMOND:3 EMERALD:10 GOLD_INGOT:5'
      rewardText: '3 diamonds, 10 emeralds and 5 gold ingots'
      moneyReward: 200
      expReward: 200
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'DIAMOND:1 EMERALD:5 GOLD_INGOT:2'
      repeatRewardText: '1 diamond, 5 emeralds and 2 gold bars'
      repeatMoneyReward: 20
      repeatExpReward: 20
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    gemcollector:
      friendlyname: 'Gem Collector'
      description: 'Collect 50 emeralds'
      icon: EMERALD
      level: 'Master'
      type: inventory
      requiredItems: 'EMERALD:50'
      takeItems: true
      itemReward: 'DIAMOND:10'
      rewardText: '10 diamonds'
      moneyReward: 200
      expReward: 200
      permissionReward: ''
      repeatable: true
      repeatItemReward: 'GOLD_INGOT:2'
      repeatRewardText: '2 gold ingots'
      repeatMoneyReward: 20
      repeatExpReward: 20
      # Max times limits how many times a challenge can be done. Comment out to make unlimited
      maxtimes: unlimited
    beaconator:
      friendlyname: 'Beaconator'
      description: 'Build a beacon and let it shine!'
      icon: BEACON
      level: 'Master'
      type: island
      requiredItems: 'BEACON:1'
      takeItems: false
      itemReward: 'SMOOTH_BRICK:20 SMOOTH_BRICK:1:20 SMOOTH_BRICK:2:20 SMOOTH_BRICK:3:20'
      rewardText: '20 blocks of every kind of stone brick'
      moneyReward: 300
      expReward: 300
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    ittakesavillage:
      friendlyname: 'It Takes A Village'
      description: 'Hold a village meeting with 10 villagers!'
      icon: STONE
      level: 'Master'
      type: island
      requiredItems: 'VILLAGER:10'
      takeItems: false
      itemReward: 'HOPPER:4'
      rewardText: '4 hoppers'
      moneyReward: 300
      expReward: 300
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    myprecious:
      friendlyname: 'My Precious'
      description: 'Build an iron golem'
      icon: NAME_TAG
      level: 'Master'
      type: island
      requiredItems: 'IRON_GOLEM:1'
      takeItems: false
      itemReward: 'NAME_TAG:1 ANVIL:1 CAULDRON_ITEM:1 IRON_BLOCK:2'
      rewardText: 'A name tag, an anvil, a cauldron and 2 iron blocks'
      moneyReward: 300
      expReward: 300
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    itsamonsterparty:
      friendlyname: "It's a Monster Party"
      description: 'Have a party - all monsters invited! Get close to a Skeleton, Zombie, Spider, Creeper and Enderman all at the same time.'
      icon: SKULL_ITEM
      level: 'Master'
      type: island
      requiredItems: 'SKELETON:1 ZOMBIE:1 SPIDER:1 CREEPER:1 ENDERMAN:1'
      takeItems: false
      itemReward: 'SKULL_ITEM:0:2 SKULL_ITEM:2:2 SKULL_ITEM:3:2'
      rewardText: 'Skulls!'
      moneyReward: 200
      expReward: 400
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    architect:
      friendlyname: 'Architect'
      description: 'Reach island level 700 (/[label] level).'
      icon: EMERALD_BLOCK
      level: 'Master'
      type: level
      requiredItems: 700
      takeItems: false
      itemReward: 'DIAMOND:5 DIRT:50 GOLD_BLOCK:5'
      rewardText: '5 diamond, 50 dirt, and 5 gold blocks'
      moneyReward: 150
      expReward: 150
      permissionReward: ''
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    skylord:
      friendlyname: 'Skylord'
      description: 'Achieve an island level of 1000'
      icon: DIAMOND_BLOCK
      level: 'Legendary'
      type: level
      requiredItems: 1000
      takeItems: false
      itemReward: 'DIAMOND:1'
      rewardText: '1 diamond and a suffix'
      moneyReward: 250
      expReward: 250
      permissionReward: ''
      rewardcommands:
       -pex user [player] group add Skylord
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    skyking:
      friendlyname: 'Skyking'
      description: 'Achieve an island level of 5000'
      icon: EMERALD_BLOCK
      level: 'Legendary'
      type: level
      requiredItems: 3000
      takeItems: false
      itemReward: 'DIAMOND:5'
      rewardText: '5 diamonds and a suffix'
      moneyReward: 250
      expReward: 250
      permissionReward: ''
      rewardcommands:
       -pex user [player] group add Skyking
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    skygod:
      friendlyname: 'Skygod'
      description: 'Achieve an island level of 10000'
      icon: BEDROCK
      level: 'Legendary'
      type: level
      requiredItems: 5000
      takeItems: false
      itemReward: 'DIAMOND:9'
      rewardText: '9 diamonds and a suffix'
      moneyReward: 250
      expReward: 250
      permissionReward: ''
      rewardcommands:
       -pex user [player] group add Skygod
      repeatable: false
      repeatItemReward: ''
      repeatRewardText: ''
      repeatMoneyReward: 0
      repeatExpReward: 0
    [/CODE][/SPOILER]

[SPOILER="Error"][CODE]03.03 18:58:51 [Server] WARN [ASkyBlock] Protection range must be even, using 300
03.03 18:58:51 [Server] ERROR Cannot load plugins/ASkyBlock/challenges.yml
03.03 18:58:51 [Server] INFO org.bukkit.configuration.InvalidConfigurationException: while parsing a block mapping
03.03 18:58:51 [Server] INFO in 'string', line 127, column 5:
03.03 18:58:51 [Server] INFO glassmaker:
03.03 18:58:51 [Server] INFO ^
03.03 18:58:51 [Server] INFO expected <block end>, but found BlockMappingStart
03.03 18:58:51 [Server] INFO in 'string', line 281, column 7:
03.03 18:58:51 [Server] INFO description: 'Get 3 apples
03.03 18:58:51 [Server] INFO ^
03.03 18:58:51 [Server] INFO at org.bukkit.configuration.file.YamlConfiguration.loadFromString(YamlConfiguration.java:57) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.bukkit.configuration.file.FileConfiguration.load(FileConfiguration.java:226) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.bukkit.configuration.file.FileConfiguration.load(FileConfiguration.java:169) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.bukkit.configuration.file.YamlConfiguration.loadConfiguration(YamlConfiguration.java:180) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at com.wasteofplastic.askyblock.commands.Challenges.reloadChallengeConfig(Challenges.java:1693) [askyblock.jar:?]
03.03 18:58:51 [Server] INFO at com.wasteofplastic.askyblock.commands.AdminCmd.onCommand(AdminCmd.java:568) [askyblock.jar:?]
03.03 18:58:51 [Server] INFO at org.bukkit.command.PluginCommand.execute(PluginCommand.java:44) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.bukkit.command.SimpleCommandMap.dispatch(SimpleCommandMap.java:141) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.bukkit.craftbukkit.v1_8_R3.CraftServer.dispatchCommand(CraftServer.java:641) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.PlayerConnection.handleCommand(PlayerConnection.java:1162) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.PlayerConnection.a(PlayerConnection.java:997) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.PacketPlayInChat.a(PacketPlayInChat.java:45) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.PacketPlayInChat.a(PacketPlayInChat.java:1) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.PlayerConnectionUtils$1.run(SourceFile:13) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511) [?:1.8.0_72]
03.03 18:58:51 [Server] INFO at java.util.concurrent.FutureTask.run(FutureTask.java:266) [?:1.8.0_72]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.SystemUtils.a(SourceFile:44) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.MinecraftServer.B(MinecraftServer.java:715) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.DedicatedServer.B(DedicatedServer.java:374) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.MinecraftServer.A(MinecraftServer.java:654) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at net.minecraft.server.v1_8_R3.MinecraftServer.run(MinecraftServer.java:557) [spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at java.lang.Thread.run(Thread.java:745) [?:1.8.0_72]
03.03 18:58:51 [Server] INFO Caused by: org.yaml.snakeyaml.parser.ParserException: while parsing a block mapping
03.03 18:58:51 [Server] INFO in 'string', line 127, column 5:
03.03 18:58:51 [Server] INFO glassmaker:
03.03 18:58:51 [Server] INFO ^
03.03 18:58:51 [Server] INFO expected <block end>, but found BlockMappingStart
03.03 18:58:51 [Server] INFO in 'string', line 281, column 7:
03.03 18:58:51 [Server] INFO description: 'Get 3 apples
03.03 18:58:51 [Server] INFO ^
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.parser.ParserImpl$ParseBlockMappingKey.produce(ParserImpl.java:570) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.parser.ParserImpl.peekEvent(ParserImpl.java:158) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.parser.ParserImpl.checkEvent(ParserImpl.java:143) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.composer.Composer.composeMappingNode(Composer.java:224) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.composer.Composer.composeNode(Composer.java:155) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.composer.Composer.composeMappingNode(Composer.java:229) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.composer.Composer.composeNode(Composer.java:155) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.composer.Composer.composeMappingNode(Composer.java:229) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.composer.Composer.composeNode(Composer.java:155) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.composer.Composer.composeDocument(Composer.java:122) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.composer.Composer.getSingleNode(Composer.java:105) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.constructor.BaseConstructor.getSingleData(BaseConstructor.java:120) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.Yaml.loadFromReader(Yaml.java:450) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.yaml.snakeyaml.Yaml.load(Yaml.java:369) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO at org.bukkit.configuration.file.YamlConfiguration.loadFromString(YamlConfiguration.java:55) ~[spigot-1.8.8.jar:git-Spigot-e4d4710-e1ebe52]
03.03 18:58:51 [Server] INFO ... 21 more
03.03 18:58:51 [Server] INFO [ASkyBlock] Checking for new updates...
03.03 18:58:51 [Server] INFO [ASkyBlock] Loading schematic New Island (island.schematic) for all players, order 1
03.03 18:58:51 [Server] INFO [ASkyBlock] Loading schematic NetherBlock Island (nether.schematic) for all players, order 0
03.03 18:58:51 [Server] INFO [ASkyBlock] Loading schematic Old Island (sb.schematic) for all players, order 2
03.03 18:58:51 [Server] INFO [ASkyBlock] Loading schematic NetherBlock Island (nether.schematic) for all players, order 0`
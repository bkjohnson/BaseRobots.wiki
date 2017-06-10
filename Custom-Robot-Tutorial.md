## Overview 

With Base Robots it is easy to create your own custom robot mod only by changing some values in XML and adding the textures you want for your robot.  This tutorial will focus on how to add content specific to Base Robots.  For more general Rimworld modding tutorials, [this is a good place to start](https://github.com/roxxploxx/RimWorldModGuide/wiki/Getting-Started-at-Modding).

## Examples

If you want to see the structure and defs for a working robot mod, here are some examples:

+ [Hauling Robots source](https://github.com/bkjohnson/HaulingRobots) and [Steam link](http://steamcommunity.com/sharedfiles/filedetails/?id=937725712)
+ [Cleaning Robots source](https://github.com/bkjohnson/CleaningRobots) and [Steam link](http://steamcommunity.com/sharedfiles/filedetails/?id=939249024)

## Defs

To add a robot you need a few different kinds of defs:

+ 1 `ThingDef` for the robot
+ 1 `ThingDef` for the disabled version of the robot.
+ 1 `ThingDef` for the robot's charging station
+ 1 `PawnKindDef` for the robot


### Thing Defs

Inside your Mod's `Defs` folder, create a new folder entitled `ThingDefs`.  This will hold the XML definition files for the above ThingDefs.  Create a new XML file inside this folder named `YOUR_ROBOT_NAME_Races.xml`.  To get started you can copy and paste the following XML into your new file:

```
<?xml version="1.0" encoding="utf-8" ?>
<ThingDefs>
    <ThingDef Class="BaseRobot.ThingDef_BaseRobot" ParentName="Thing_BaseRobot">
		<defName>YOURROBOT</defName>
		<label>WHATEVER YOU WANT</label>
		<description>WHAT DOES THIS ROBOT DO</description>
		<uiIconPath>Things/Pawn/Humanlike/UI/IconHuman</uiIconPath>
		<statBases>
			<MarketValue>1300</MarketValue>
			<MoveSpeed>5.85</MoveSpeed>
			<Flammability>1.0</Flammability>
			<ComfyTemperatureMin>-30</ComfyTemperatureMin>
			<ComfyTemperatureMax>45</ComfyTemperatureMax>
			<LeatherAmount>0</LeatherAmount>
		</statBases>
		<verbs>
			<li>
				<verbClass>Verb_MeleeAttack</verbClass>
				<defaultCooldownTime>1.45</defaultCooldownTime>
				<meleeDamageBaseAmount>1</meleeDamageBaseAmount>
				<meleeDamageDef>Blunt</meleeDamageDef>
				<linkedBodyPartsGroup>LeftHand</linkedBodyPartsGroup>
			</li>
		</verbs>
		<race>
			<body>BaseRobot</body>
			<baseBodySize>0.6</baseBodySize>
			<baseHungerRate>0.5</baseHungerRate>
			<baseHealthScale>0.6</baseHealthScale>
		</race>
		<robotWorkTypes>
			<li>
				<workTypeDef>WORKTYPE</workTypeDef>
				<priority>1</priority>
			</li>
		</robotWorkTypes>
		<destroyedDef>YOURROBOT_disabled</destroyedDef>
		<allowLearning>false</allowLearning>
	</ThingDef>

</ThingDefs>
```

I'll be focusing on the values that I wrote in `ALL CAPS`, you can ignore the others if you wish or modify them to change various things about your robot.

**DefName**

`<DefName>` is how the game refers to your robot, so choose something easy to read that doesn't have any spaces.

**Label** 

`<Label>` is what your robot will be displayed as.  If you don't name your robot this is what you will see it listed as on the map.  If you do name it, the name will be shown on the map but in the **Robots** tab it will be shown as `<name>, <label>`.

**Description**

`<Description>` is the text that will get shown on the robot's information tab.  It could be something as simple as `This is a melee combat robot`, or you could choose to elaborate a bit more, such as:

> Equipped with a diamond-sharpened sword and able to instantly recognize and respond to enemy actions, this robot is second to none when it comes to melee combat.  Just make sure it has enough battery for combat!

**workTypeDef**

`<workTypeDef>` - This is what will determine what your robot actually does.  Existing `workTypeDef`s that you can choose from are:

+ Research
+ Cleaning
+ Hauling
+ Crafting
+ Art
+ Tailoring
+ Smithing
+ Plantcutting
+ Mining
+ Growing
+ Construction
+ Hunting
+ Cooking
+ Handling
+ Warden
+ Flicker
+ Doctor
+ Firefighter

**Skill Levels**

If you wish your robot to be more/less skilled for a particular skill, you can add the following **underneath** `<robotWorkTypes>`, changing values where appropriate:

```
<robotSkills>
        <li>
            <skillDef>Mining</skillDef>
            <level>20</level>
            <passion>Major</passion>
        </li>
</robotSkills>
```

**destroyedDef**

This should be whatever your `<defName>` is followed by "_disabled".


---


The next file to add is for your "Disabled" `ThingDef`.  Like before, create an XML file inside `ThingDefs` named `YOURMODNAME_disabled.xml`.  You can copy and paste the following to get started:

```
<?xml version="1.0" encoding="utf-8" ?>
<ThingDefs>

	<ThingDef ParentName="DisabledBase">
		<defName>YOURROBOT_disabled</defName>
		<label>YOURROBOT (disabled)</label>
		<description>DISABLED DESCRIPTION</description>
		<graphicData>
			<texPath>Things/YOURMOD/YOURROBOT_DISABLEDTEXTURE</texPath>
			<graphicClass>Graphic_Single</graphicClass>
			<drawSize>(1.7,1.7)</drawSize>
		</graphicData>
		<statBases>
			<WorkToMake>15000</WorkToMake>
			<Mass>12</Mass>
		</statBases>
		<soundDrop>ChunkRock_Drop</soundDrop>
		<butcherProducts>
			<Steel>25</Steel>
		</butcherProducts>
		<costList>
			<Steel>35</Steel>
			<Component>5</Component>
		</costList>
	</ThingDef>

</ThingDefs>
```

**defName**

This should be the `<defName>` you used for your robot in the previous file followed by `_disabled`.

**label**

List the name of your robot here

**texPath**

This is the file path to the texture to use for your disabled robot.  Textures will be covered in more detail later.


---


The final `ThingDef` you'll add is for the recharging station, and this is where you can decide whether or not your robot will be craftable.  In the same folder create a new file called `YOURMODNAME_Buildings_RechargeStation.xml` and copy and paste the following code to get started:

```
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

	<ThingDef Class="BaseRobot.ThingDef_BaseRobot_Building_RechargeStation" ParentName="Thing_BaseRechargeStation">
		<defName>YOURROBOT_RechargeStation</defName>
		<label>CHARGING STATION LABEL</label>
		<description>This station comes equipped with a specialized robot.</description>
		<graphicData>
			<texPath>Things/Building/YOURROBOT_RechargeStation/YOURROBOTRechargeStation</texPath>
			<graphicClass>Graphic_Multi</graphicClass>
			<shaderType>CutoutComplex</shaderType>
			<drawSize>(1.7,1.7)</drawSize>
			<damageData>
				<rect>(0.05,0.05,0.95,0.95)</rect>
			</damageData>
		</graphicData>
		<Size>(2,2)</Size>
		<recipeMaker>
			<workSpeedStat>SmithingSpeed</workSpeedStat>
			<workSkill>Crafting</workSkill>
			<effectWorking>Smith</effectWorking>
			<soundWorking>Recipe_Smith</soundWorking>
			<recipeUsers>
				<li>TableMachining</li>
			</recipeUsers>
			<workAmount>10000</workAmount>
			<unfinishedThingDef>UnfinishedComponent</unfinishedThingDef>
		</recipeMaker>
		<costList>
			<Steel>100</Steel>
			<Component>4</Component>
		</costList>
		<minifiedDef>AIRobot_MinifiedRechargeStation</minifiedDef>
		<fillPercent>0.25</fillPercent>
		<statBases>
			<MaxHitPoints>50</MaxHitPoints>
			<Beauty>0</Beauty>
			<WorkToMake>3000</WorkToMake>
			<MarketValue>1600</MarketValue>
			<Mass>10</Mass>
		</statBases>

		<secondaryGraphicPath>Things/Building/YOURROBOT_RechargeStation/RechargeStation_Empty</secondaryGraphicPath>
		<spawnThingDef>YOURROBOT</spawnThingDef>
		<rechargeEfficiency>1.0</rechargeEfficiency>
	</ThingDef>

</Defs>
```

**defName**

As before, use the `<defName>` of your robot here followed by `_RechargeStation`

**label**

If you choose to make your robot craftable this is what will be listed in the bill for it.

**texPath**

Textures will be covered in more detail later.  Don't forget to come back and use the right path!

**spawnDef**

Make sure this is the same as your robot's `<defName>`.  This is how your robot will actually be created.

**Craftable Robots**

If you want your robot to be craftable at the Machining Table feel free to tweak values in `<recipeMaker>` and `<costList>` such as the materials required to build your robot.  If you don't want your robot to be craftable (all robots using Base Robots` can be bought from exotic traders by default) then delete both of these sections.


### Pawn Defs

In addition to all of those `ThingDefs`, you also need to define a pawn for your robot.  Inside the `Defs` folder create a new folder called `PawnKindDefs`.  Inside this folder create an XML file called `YOURMOD_PawnKinds.xml` and paste the following code into it to get started:

```
﻿<?xml version="1.0" encoding="utf-8" ?>
<Defs>

	<PawnKindDef>
		<defName>YOURROBOT</defName>
		<label>ROBOT LABEL</label>
		<race>YOURROBOT</race>
		<combatPower>999999</combatPower>
		<chemicalAddictionChance>0.0</chemicalAddictionChance>
		<baseRecruitDifficulty>1</baseRecruitDifficulty>
		<backstoryCategory>Spacer</backstoryCategory>
		<isFighter>false</isFighter>
		<wildSpawn_spawnWild>false</wildSpawn_spawnWild>
		<lifeStages>
			<li>
				<bodyGraphicData>
					<texPath>Things/YOURMOD/YOURROBOT</texPath>
					<graphicClass>Graphic_Multi</graphicClass>
					<drawSize>(1.7,1.7)</drawSize>
					<shadowData>
						<volume>(0.2, 0.1, 0.2)</volume>
						<offset>(0,0.5,0)</offset>
					</shadowData>
				</bodyGraphicData>
			</li>
		</lifeStages>
		<weaponMoney>
			<min>0</min>
			<max>0</max>
		</weaponMoney>
		<weaponTags>
			<li>Gun</li>
		</weaponTags>
		<apparelTags>
			<li>Spacer</li>
		</apparelTags>
		<apparelMoney>
			<min>0</min>
			<max>0</max>
		</apparelMoney>
		<gearHealthRange>
			<min>0.2</min>
			<max>2.0</max>
		</gearHealthRange>
		<invNutrition>0.05</invNutrition>
		<apparelIgnoreSeasons>true</apparelIgnoreSeasons>
		<apparelAllowHeadwearChance>0.04</apparelAllowHeadwearChance>
		<backstoryCryptosleepCommonality>0.04</backstoryCryptosleepCommonality>
		<forceNormalGearQuality>false</forceNormalGearQuality>
	</PawnKindDef>

</Defs>
```

**defName & race**

Make sure you properly match these to your robot

**texPath**

Don't forget to come back later and make sure your paths are right!


## Textures

This is the other main part of your robot mod.  Your textures should have a resolution of 128 x 128 pixels.  If you haven't created any textures before I recommend using [Inkscape](https://inkscape.org/en/).  I use it for creating all of my textures as I generally prefer creating in vector art and then exporting to PNG.

As you saw earlier in the defs, you will need to have a specific folder structure to store your textures.  First you need a `Textures` folder inside of your mod.  Inside of this folder add a `Buildings` folder to store textures for your charging station and a folder named after your robot.

Inside the folder for your robot textures you will have to add three textures for your robot.  These files are for the front, back, and side view of your robot.  After you're done your `Textures` folder should look like this:

```
Textures/Things/YOURROBOT/YourRobot_back.png
Textures/Things/YOURROBOT/YourRobot_front.png
Textures/Things/YOURROBOT/YourRobot_side.png
```

The next step is to create textures for your recharging station.  This will require double the amount of textures because you need 3 textures for what your station looks like when empty and 3 more for what it looks like when it has the robot on it charging.  In addition to the 3 files from above, your `Textures` folder should have these files:

```
Textures/Things/Building/YOURROBOT_RechargeStation/YourRobotRechargeStation_back.png
Textures/Things/Building/YOURROBOT_RechargeStation/YourRobotRechargeStation_front.png
Textures/Things/Building/YOURROBOT_RechargeStation/YourRobotRechargeStation_side.png
Textures/Things/Building/YOURROBOT_RechargeStation/RechargeStation_Empty_back.png
Textures/Things/Building/YOURROBOT_RechargeStation/RechargeStation_Empty_front.png
Textures/Things/Building/YOURROBOT_RechargeStation/RechargeStation_Empty_side.png
```


### Language Support

In addition to the Defs and Textures, please add an XML file for your language.  You can put it in `Languages/YOUR_LANGUAGE/DefInjected/ThingDef/YourRobot.xml` and fill in the following details:

```
﻿<?xml version="1.0" encoding="utf-8" ?>
<LanguageData>

	<YourRobot_RechargeStation.label>LABEL</YourRobot_RechargeStation.label>
	<YourRobot_RechargeStation.description>DESCRIPTION</YourRobot_RechargeStation.description>

	<YourRobot.description>DESCRIPTION</YourRobot.description>

	<YourRobot_disabled.label>LABEL</YourRobot_disabled.label>
	<YourRobot_disabled.description>DESCRIPTION</YourRobot_disabled.description>

</LanguageData>
```
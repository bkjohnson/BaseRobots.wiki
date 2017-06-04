## Overview 

With Base Robots it is easy to create your own custom robot mod only by changing some values in XML and adding the textures you want for your robot.  This tutorial will focus on how to add content specific to Base Robots.  For more general Rimworld modding tutorials, [this is a good place to start](https://github.com/roxxploxx/RimWorldModGuide/wiki/Getting-Started-at-Modding).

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

**destroyedDef**

This should be whatever your `<defName>` is followed by "_disabled".


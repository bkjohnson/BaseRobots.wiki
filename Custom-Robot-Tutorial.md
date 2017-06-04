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


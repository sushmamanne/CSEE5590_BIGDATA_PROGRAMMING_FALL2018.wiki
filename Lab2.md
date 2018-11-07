# BIGDATA PROGRAMMING LAB2
## TEAM STRUCTURE
## Team ID: 3
## Member 1: Sushma Manne 
## Class ID: 3
## Member 2: Raju Nekadi
## Class ID: 7
## Sushma's Github link: https://github.com/sushmamanne/CSEE5590_BIGDATA_PROGRAMMING_FALL2018
## Raju's Github link: https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/tree/master/Lab2
## Video link for solr: https: //youtu.be/X9Exh39RCxE
## Video link for hive & cassandra:  https://youtu.be/wXLF-XWhBbU

### 
Introduction:

In Lab2, we be using various Big Data frameworks tools like hive, solr and Cassandra along with various datasets.

Objective:

The main aim of this Lab is to any of the given sample dataset and perform various queries using
Hive, solr and Cassandra tools.

Approaches:
For this Lab we have uses Super heroes dataset for Hive framework and perform create insert and select queries to get meaningful insight.

For Cassandra we have picked the Coursera use case model and performed various create, insert and select queries to get meaningful data.

For Solr we have used superheros dataset and perform various queries to get answers.

Workflow:

Hive Queries:
We used the super hero dataset for Hive use case.

1.   Create the heroes table.

![](https://github.com/sushmamanne/CSEE5590_BIGDATA_PROGRAMMING_FALL2018/blob/master/Lab2/documentation/Hive1.png?raw=true)

2.   Load the heroes table using the load statement

![](https://github.com/sushmamanne/CSEE5590_BIGDATA_PROGRAMMING_FALL2018/blob/master/Lab2/documentation/Hive2.png?raw=true)

3.   Created the Heroes Super powers Table.
![](https://github.com/sushmamanne/CSEE5590_BIGDATA_PROGRAMMING_FALL2018/blob/master/Lab2/documentation/Hive3.png?raw=true)

4.   Load heroes Power table.
https://github.com/sushmamanne/CSEE5590_BIGDATA_PROGRAMMING_FALL2018/blob/master/Lab2/documentation/Hive4.png?raw=true

5.   Create the super_ heroes_total power table from hero’s power table.

CREATE TABLE IF NOT EXISTS heroes_super_powers_total (hero_names String
+super_power_total INT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ‘ +’ LINES TERMINATED BY ‘\n’;

INSERT INTO heroes_super_power_total
Select hero_names ,(Agility +AcceleratedHealing  +LanternPowerRing
+DimensionalAwareness +ColdResistance +Durability +Stealth +EnergyAbsorption
+Flight +
DangerSense +UnderwaterBreathing +Marksmanship +WeaponsMaster
+PowerAugmentation +AnimalAttributes +Longevity +INTelligence +SuperStrength
+Cryokinesis +Telepathy +
EnergyArmor +EnergyBlasts +Duplication +SizeChanging +DensityControl +Stamina
+AstralTravel +AudioControl +Dexterity +Omnitrix +SuperSpeed +Possession
+AnimalOrientedPowers +
WeaponBasedPowers +Electrokinesis +DarkforceManipulation +DeathTouch
+Teleportation +EnhancedSenses +Telekinesis +EnergyBeams +Magic +Hyperkinesis
+Jump +Clairvoyance +DimensionalTravel +
PowerSense +Shapeshifting +PeakHumanCondition +Immortality +Camouflage
+ElementControl +Phasing +AstralProjection +ElectricalTransport +FireControl
+Projection +Summoning +EnhancedMemory +
Reflexes +Invulnerability +EnergyConstructs +ForceFields +SelfSustenance
+AntiGravity +Empathy +PowerNullifier +RadiationControl +PsionicPowers +Elasticity
+SubstanceSecretion +ElementalTransmogrification + TechnopathCyberpath +PhotographicReflexes +SeismicPower +Animation
+Precognition +MindControl +FireResistance +PowerAbsorption +EnhancedHearing
+NovaForce +Insanity +Hypnokinesis +AnimalControl +NaturalArmor +
INTangibility +EnhancedSight +MolecularManipulation +HeatGeneration +Adaptation
+Gliding +PowerSuit +MindBlast +ProbabilityManipulation +GravityControl
+Regeneration +LightControl +Echolocation +Levitation +
ToxinDiseaseControl +Banish +EnergyManipulation +HeatResistance +NaturalWeapons
+TimeTravel +EnhancedSmell +Illusions +Thirstokinesis +HairManipulation
+Illumination +Omnipotent +Cloaking +ChangingArmor +PowerCosmic + Biokinesis +WaterControl +RadiationImmunity +VisionTelescopic
+ToxinDiseaseResistance +SpatialAwareness +EnergyResistance +TelepathyResistance
+MolecularCombustion +Omnilingualism +PortalCreation +Magnetism
+MindControlResistance +
PlantControl +Sonar +SonicScream +TimeManipulation +EnhancedTouch
+MagicResistance +Invisibility +SubMariner +RadiationAbsorption + INTuitiveaptitude
+VisionMicroscopic +Melting +WindControl +SuperBreath +Wallcrawling +VisionNight
+
VisionInfrared +GrimReaping +MatterAbsorption +TheForce +Resurrection
+Terrakinesis +VisionHeat +Vitakinesis +RadarSense +QwardianPowerRing
+WeatherControl +VisionXRay +VisionThermal +WebCreation +RealityWarping
+OdinForce +
SymbioteCostume +SpeedForce +PhoenixForce +MolecularDissipation +VisionCryo
+Omnipresent +Omniscient) from heroes_super_powers;

6.   Select statement from heroes and heroes super powers total table.

1.select hero_names,super_power_total from heroes_super_power_total SORT BY
super_power_total ASC limit 5;



2.select hero_names,super_power_total from heroes_super_power_total SORT BY
super_power_total desc limit 5;



3.select count(hero_name) CountHero,hero_publisher from heroes where hero_publisher group by(hero_publisher);


4. select count(hero_name) CountHero,hero_gender from heroes  group by(hero_gender);



5. select MAX(hero_height) MAXHEIGHT,hero_gender from heroes  group by(hero_gender);



7.   select MAX(hero_weight) MAXWEIGHT,hero_gender from heroes  group by(hero_gender);




8.   Select count(hero_alignment),hero_alignment from heroes where hero_gender='Male' group by (hero_alignment);






9.   select count(hero_alignment),hero_alignment from heroes where hero_gender=‘Female' group by (hero_alignment);



9.select count(hero_race),hero_race from heroes  group by (hero_race) ORDER BY
hero_race asc limit 5;


10. select distinct(hero_skin_color) from heroes;







Cassandra : Coursera Use Case




First start with creating the Keyspace for Coursera usecase .



Then create the Courses_By_learner  tables









Then insert the data in Courses_by_learner table






Then we have run the three queries as shown below.

1.  Select course id, learner id , learner name where course reg date reater than 2017-01-01.










2.  Select course fee, course name, for course fee greater than 800.






3.  Select course fee learner name where course name DATA SCIENCE.


Solr Use Case:

Super Heroes Dataset:




1.  Details of  superheroes with name SILK













Query Time : 2msec
2. Details of superheroes whose Publisher is Marvel Comics and  has brown
Hair_color and sort by Weight in descending order.



Query Time: 1msec

3. Count top 15 Female Superheroes


4. Details (only name, Race, Alignment,Gender) of superheroes whose name has Black



Query Time : 2msec




5. Top 20  Superheroes whose race is ‘Human’ and Height range is 150 - 250.





6. Search for DC Comics within 1 word from each other (Proximity)



Query Time: 61msec




7. Details of Superheroes whose name starts with T and ends with R


8. Details of Superheroes whose Height is greater than 150 and sort by Height in descending and Weight in ascending order.



Query Time: 1msec

9. Details of Female Superheroes with blue eyes and sort by  Height in descending order.


10. Details of Superheroes with either White Hair colour or Grey Skin colour.



Query Time: 2msec




Evaluation:

We can see that Cassandra, Solr and hive framework tools can handle with any type of data and we can get meaningful insights from it.



Conclusion: Cassandra, Solr and Hive can work with Complex type of dataset very efficiently. 





1. Pull the latest version of the tracker project from github. (you may a problem ding this. Git may report conflicts (we both changed the same file in a way it can't resolve.). If so let me know and I'll help.

2. In the Bicycle class a new method mySpeed was created in the latest commit.  It return the speed of the bike bases on its cadence and gear in inches per minute. Modify to to return the seed in miles per hour. 

3. Since speed is determined by cadence and gear, the field speed should really never have been in the class. So remove it. You will have to remove all reference to it. So delete the speedUp and applyBrakes methods and change the printStates method to print the speed by invoking the mySpeed() method.

4. In the Bicycle class the gear the bike is in is represented by the field "int gear" where the integer is the gear measured  in inches. Let's represent the gear more realistically as a new Class Gear. This class will have two fields 
    * "int chainRingTeeth"
    * "int sprocketTeeth"
and one method "int computeGearInches()" return the size of the gear as an int  using the formula found in [wikipedia Gear Inches](https://en.wikipedia.org/wiki/Gear_inches)

5. In the Bicycle class, change the field "int gear" to "Gear gear" and make changes so the code works.  You will have to figure out a way to replace the changeGear method and to compute speed correctly.



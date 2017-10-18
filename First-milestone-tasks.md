In the first milestone each of us should do following:
* Create Entity class (implement correctly equals, hashcode by hybernate specification)
* Create Dao class for the Entity, [GRUD](https://cs.wikipedia.org/wiki/CRUD) operations are good enough
  * The Dao interface class needs to have a proper JavaDoc for all of its methods.
* Create Test for a Dao impl class that you did not implement
  * Each test should test all methods from the Dao interface and test extreme cases. Each test should test only one situation. (E.g. one test if the method throws a nullpointer exception for null argument given and another test for testing that the method returned null when nothing was found.)

Entities that we should create:
* Monster (e.g. HeadlessZombie, ThreeLegBigChickenBadassMutant,...)
  * With attributes like id, name, weight, height, agility, level of badassness,...
* Weapon (e.g. Shotgun, AK47,...)
  * With attributes like id, name, gun-reach, ammunation used,...
* Areas where the monsters live
  * With attributes like id, name, description, area
* User
  * With attributes like id, first name, second name, role{admin, regular user}, age ...

In every class that you create, add a `@author` parameter with your name.

Before you will start working on the project dont forget to **fork it!** We will use pull request to apply our changes to the code.

Tasks:

|       Name       |    Entity        | Tested dao impl    | Usecase diagram   | Class diagram   |
|------------------|------------------|--------------------|-------------------|-----------------|
| Vojtěch Sassmann | Monster          |        ?           |          ?        |     ?           |
|  Peter Balčirák  |        ?         |        ?           |          ?        |     ?           |
|  Pavel Vyskočil  |        ?         |        ?           |          ?        |     ?           |
|     Jan Gol      |        Area         |        ?           |          ?        |     ?           |

Additional notes:


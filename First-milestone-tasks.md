In the first milestone each of us should do following:
* Create Entity class (implement correctly equals, hashcode by hybernate specification)
* Create Dao class for the Entity, [GRUD](https://cs.wikipedia.org/wiki/CRUD) operations are good enough
  * The Dao interface class needs to have a proper JavaDoc for all of its methods.
* Create Test for a Dao impl class that you did not implement
  * Each test should test all methods from the Dao interface and test extreme cases. Each test should test only one situation. (E.g. one test if the method throws a nullpointer exception for null argument given and another test for testing that the method returned null when nothing was found.)

Entities that we should create:
* Some creatures (e.g. HeadlessZombie, ThreeLegBigChickenBadassMutant,...)
  * With attributes like name, weight, height, agility, level of badassness,...
* Some weapons (e.g. Shotgun, AK47,...)
  * With attributes like name, gun-reach, ammunation used,...
* Areas where the monsters live
  * With attributes like name, description, area
We should have atleast one creature, one weapon and one area. I am not sure if we should create User entity since the app should distinguish between a regular user and admin. But since we do not have to implement all entities in the first milestone, we can delay this decision to the next milestone.

In every class that you create, add a `@author` parameter with your name.

Before you will start working on the project dont forget to **fork it!** We will use pull request to apply our changes to the code.

Tasks:

|       Name       |    Entity        | Tested dao impl    | Usecase diagram   | Class diagram   |
|------------------|------------------|--------------------|-------------------|-----------------|
| Vojtěch Sassmann | ChickenMutant    |        ?           |          ?        |     ?           |
|  Peter Balčirák  |        ?         |        ?           |          ?        |     ?           |
|  Pavel Vyskočil  |        ?         |        ?           |          ?        |     ?           |
|     Jan Gol      |        ?         |        ?           |          ?        |     ?           |

Additional notes:


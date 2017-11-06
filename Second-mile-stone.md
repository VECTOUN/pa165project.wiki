In this mile stone each of us should do the following:
* Create a DTO object (MonsterDTO, WeaponDTO, UserDTO, AreaDTO)
  * inside the api module (will be created soon)
* Create a facade interface
  * inside the api module
* Create a service layer
  * inside the service module
* Create a facade implementation 
  * inside the service module 

* The methods located in the facade interface are those methods, which will be the main API of our application. All of the methods should represent final version of the operations which will be available in our application.
 We should think of atleast 2 nontrivial buisiness methods (in service layer) but we can have more.

* We have to make sure that DataAccessException or its subclass is thrown in case of any exception on the DAO layer. So in the service layer we will catch the exceptions which can be thrown from the DAO and throw the DataAccessException.

* Implement simple unit tests for facade layer. Just one simple test per method is enough. This is mainly so that it’s easy to verify the Facade layer works;

* There must be extensive unit tests for the service layer (particularly for your 2 business functions) and all the tests of service layer must use Mock DAO objects;

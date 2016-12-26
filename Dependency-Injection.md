1. If there are two completely unrelated classes, changes in one will have no impact on other. 
2. Classes cannot work without relationships with other classes.
3. So, there needs to be a mechanism to connecting classes (dependency).
4. Dependency between classes was solved by making dependency class member of dependent class.
5. By making one class member of other class, it becomes responsibility of the dependent class to take care of everything.

###Types of Coupling
* Not coupled - Changes in once classhas no relevence in other class.
* Tightly coupled - Changes in one class costs other class to change as well.
* Loosely Coupled - Two classes are related but changes in one don't have impact on other. 

##Terms
* Dependent Class - e.g. CarShowroom, The class which is dependent on dependency class
* Dependency Class - e.g. Car, The class which is being dependent on.

### Definations
* Beans - Object of a POJO class
* Container - Holder of all beans

## Annotations
1. @Configuration - This tells spring framework about the class that is capable of providing functions to create beans 
2. @Bean - This tells spring framework about the functions capable of creating beans 
3. @Scope - This tells spring the object type - singleton or prototype

### What Spring provides ?
* It takes the responsibility of object creation & entire life-cycle.
* It creates both dependent class objects & dependency class objects.
* It wires/develops the responsibility of correcting objects/beans of different classes.
 
* ApplicationContext - Using this interface, application can request spring framework to create objects. 
* AnnotationConfigApplicationContext - Implementation class
* Beans by default are singleton.@Scope can be used to make them prototype

###Using Spring to create objects
* Create a Maven Project, add dependecies

    `<dependency>`
      `<groupId>org.springframework</groupId>`
      `<artifactId>spring-context</artifactId>`
      `<version>4.3.1.RELEASE</version>`
    `</dependency> `


  
#Technical Document#

###Introduction###

Welcome to the technical document for our latest game Starcraft Last Hope.

In this document you are going to find the following: the Code style, the versioning, the target hardware, the branching policy, the performance profiler tool and the UML.

Technical document for Starcraft Last Hope. Read carefully and come back any time you need to keep sure you are following the guidelines.

--------------------------------------------------------------------------------------------------------------------------

###Code Style

*Files:* 	UpperCamelCase
```
FooFile.txt

```

*Classes:*     UpperCamelCase
```
type FooClass()
{


};
```

*Methods:*     UpperCamelCase
```
type FooMethod()
{


};
```
 	
**const corrected** depending if it applies. (not changing the internal state of the class)


*Variables:*	lowercase_separated_by_underscores (using vertical alignment

```
type     this_is_a_variable_gnom_gnom;
type     this_is_a_second_variable_gnom_gnom;
```
*Constants:* 	ALL_UPPER_CASE

```
#THIS_IS_A_CONSTANT_YEH_YEH
```


*Indendation:* Allman style

```
for(init; condition; increment)
{
	
}
```
--------------------------------------------------------------------------------------------------------------------------

###Versioning###

**[major].[minor].[revision].[build_number]**

```
○ major: Full development cycle resulting in a Major upgrade.

○ minor: One relevant feature implemented.

○ revision: Bugfix

○ build number: Any commit
```


**0.1**

```
○ map painting with layers
○ camera
```


**0.2**

```
○ Entity manager
○ basic UI
○ initial units
```


**0.3**

```
○ group pathfinding 
○ initial base
```


**0.4**

```
○ basic enemy with basic logic and attack
○ create units with cost
```


**0.5**

```
○ wave system
○ puntuation
○ winning losing cicle
```


**0.6**

```
○ better UI
○ mini map
○ queue orders
```


**0.7**

```
○ fog of war
○ construct buildings
```


**0.8**

```
○ particles
○ all units with respective atacks and IA
```


**0.9**

```
○ nuclear bomb basic system
```


**1.0**

```
○ finish nuclear bomb system
○ conclude all things
```

--------------------------------------------------------------------------------------------------------------------------
###Target Hardware###

PC 32bits with at least Windows 7



--------------------------------------------------------------------------------------------------------------------------

###Branching Policy###

We will only make a branch for testing code or parallel work while fixing bugs.



--------------------------------------------------------------------------------------------------------------------------


###Performance Utility###

**Brofiler**

We are going to use brofiler as a tool to measure the performance of our methods, game loops, pathfinding and pretty much everything.

*The policy will be that the code guys along with the QA are going to use such tool to speed the performance of our game. from each time a critical part of the code is implemented.*

[Brofiler Tutorial](https://github.com/bombomby/brofiler/wiki )


--------------------------------------------------------------------------------------------------------------------------

![](http://www.uml.org/images/logos/UML-Logo.jpg)

[LINK](https://github.com/crandino/StarCraft/wiki/UML)

[HOME] (https://github.com/crandino/StarCraft/wiki)

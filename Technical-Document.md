#Technical Document#

###Introduction###

Welcome to the technical document for our latest game Starcraft Last Hope.

In this document you are going to find the following: The Code style, the performance profiler tool, the branching, the UML, and so on.. (Aleix acaba aquesta part).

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


*Variables:*	lowercase_separated_by_underscores

```
this_is_a_variable_gnom_gnom;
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

**<major>.<minor>.<revision>.<build number>**

```
○ major: Full development cycle resulting in a Major upgrade.

○ minor: One relevant feature implemented.

○ revision: Bugfix

○ build number: Any commit
```



--------------------------------------------------------------------------------------------------------------------------






###Performance Utility###

**Brofiler**

We are going to use brofiler as a tool to measure the performance of our methods, game loops, pathfinding and pretty much everything.

*The policy will be that the code guys along with the QA are going to use such tool to speed the performance of our game. from each time a critical part of the code is implemented.*

[Brofiler Tutorial](https://github.com/bombomby/brofiler/wiki )


--------------------------------------------------------------------------------------------------------------------------

![](http://www.uml.org/images/logos/UML-Logo.jpg)

[LINK](https://github.com/crandino/StarCraft/wiki/UML)




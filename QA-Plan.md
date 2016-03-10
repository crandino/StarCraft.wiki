
###Stabilization procedure
#####How stabilization will happen in Starcraft Last Hope

  * We will start in v0.1.0
  * Prototype will be v0.5.0
  * Final release will be v1.0.0

The meaning of this is:
* First number is the release number.
* Second number is for major updates
 * _e.g. When the fog of war is implemented_ 
* Third number is for minor updates.
 * _e.g. Changes in console module_

***

###Bug Classification 
* **Critical bug**
 
  Bug that prevent continued gameplay or progression. :
 * Bug that prevents the tester to do the testing
 * Bug that requires the user to restart the app
* **High priority bug**

  General bug that negatively affect gameplay, but don’t produce crash. Examples of this kind of bug can be the following:  
 * Missing sounds effects or music
 * Collision bugs where the 3D object can pass completely or mostly through another object
 * Objects have missing, incorrect or corrupted graphics
* **Low priority bug**
  
  Bug that don’t significantly affect gameplay, and is difficult for the average consumer to notice or detect. One example of this kind of bug is: 
 * Objects have a small patch of corrupted or missing graphics.

***
###Bug types
In Starcraft last hope, we have a classification according to the type of bug. Will be the following:
* Crash
* Gameplay
* UI
* IA
* Collision
* Graphics
* Sound
* Text
 
To notify the bugs to the development team, we will use the following table.

![Repro_case](http://i.imgur.com/jpBwTgt.png) 

This table should be accompanied by a screenshot of the bug.
***
###PlayTesting
In this section we will explain how we will do the tests in the different stages of Starcraft last hope. All the tests will be done every major update.
* Pre-production
 * The tests will be directed testing(test cases) and their duration will be around 15 minutes
   * _What it is_

      The development team has specific areas or features of the game that they want the testers to focus on.
    * _How to do it_
      
      In pre-production stage, the member of the team doing the tests will be the QA lead. The goal of this test is to complete each action that is requested by the development team.

    * _Flow chart of the process_

    **[LINK](http://i.imgur.com/HEODGwD.png)**
![pre_flow](http://i.imgur.com/HEODGwD.png)
 
* Alpha
 * The tests will be directed testing and their duration will be around 30-45 minutes
   * _What it is_

      Same as pre-production stage
    * _How to do it_
      
      In alpha stage, all the team will be doing the tests.  The goal of this test is to complete each action that is requested by the development team

    * _Flow chart of the process_
    
    **[LINK](http://i.imgur.com/lY3YNXm.png)**
![alpha_flow](http://i.imgur.com/lY3YNXm.png)

* Beta
 * The tests will be exploratory testing and their duration will be around 45-60 minutes
   * _What it is_

      With this method of testing, the testers will not be guided by the production team. This is the best method to catch bugs that are unseen by programmers. Many bugs are discovered by the unpredictability and diversity of testers play styles. 
    * _How to do it_
      
      In Beta stage, the testers will be external players of the production team. The production team can give tips when performing the exploratory testing. e.g.
       * Try to "break" the game
       * Unconventional play style
       * Use everything everywhere
       * Minimize actions
       * Maximize actions

    * _Flow chart of the process_
       
     **[LINK](http://i.imgur.com/UYBnPpN.png)**
![beta_flow](http://i.imgur.com/UYBnPpN.png)



***

.. contents:: Table of Contents

.. author:: James Ramm

.. date:: July 12, 2014


Status
------

- **Discussion**


Branches and Pull requests
--------------------------


Abstract
--------

Plots which are composed of a number of artists (such as `axes.pie`) should be implemented as a class, so that all artists are encapsulated within the class. 
This will allow easier artist wrangling after it is created. 

Detailed description
--------------------
Many more complex plots (e.g pie charts) require the creation of multiple artists. These artists are returned by the plotting routine in a list.
Really, artist collections which describe a single 'plot' should be encapsulated within a class so that:

- Artist wrangling is easy. I.e change the edge color of all the `patch.wedge` instances in a pie chart
- Removing all the artists comprising a single plot can be done with a single call

Example usage would be along the lines of:

    myPie = Pie(*args, **kwargs) 
    myPie.artists() # returns all the artists associated with Pie
    myPie.artists(type = matplotlib.patches.Wedge) #Returns artists of Wedge type
    myPie.remove() #Removes all artists associated with myPie from the axes
    myPie.update() #Update the properties of a single artist or all artists of a certain type


Implementation
--------------

Backward compatibility
----------------------

Alternatives
------------


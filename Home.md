# Section A:

## A.1)State of System:

All parts of this assignment are functioning, as far as I know. I never found uses for the get methods in Address Entry, though. Other than the getLastName method, the rest are not used.

## A.2)List of Classes:

### AddressBookApplication:

This class has the main function and a few other helper methods that I made just to make the main function not look too cluttered. The Menu selection in the main method could be made more efficient, because in the worst case, to determine which option is chosen, we have a runtime of O(6), but that's not really that bad. 

### AddressBook:

This is where most of our algorithms lie. We have our list/sort and both search algorithms in this class. In addition, the main data structure is in this class. I chose to use a Vector. In our sorting/listing method, I simply used Java's basic Collections sort. This algorithm has a big O of O(n log n), same as merge sort. But, my algorithm lists these things out again, so realistically, this method runs at O(2n log n). My search algorithm is simple. It iterates through the entire array no matter what, and reports back everything it finds, so our big O is O(n). I use this same algorithm to search and remove, so that is also O(n).

### AddressEntry:

There are no algorithms or data structures in this class.

### Menu:

There are no algorithms or data structures in this class.

# Section B: 

[JavaDoc](http://csweb01.csueastbay.edu/~fr5826/addressBook/allclasses-index.html)

# Section C: UML/Design: contains the following
## C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.

![UML](images/UML.jpg)

# Section D: Working Screenshots: screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:
## D.1) Work Instance 1:

![Screenshot1](images/Capture10.PNG)
![Screenshot2](images/Capture11.PNG)
![Screenshot3](images/Capture12.PNG)

## D.2) Work Instance 2: 

![Screenshot4](images/Capture13.PNG)
![Screenshot5](images/Capture14.PNG)
![Screenshot6](images/Capture15.PNG)

## D.3) Work Intsance 3:

![Screenshot7](images/Capture16.PNG)
![Screenshot8](images/Capture17.PNG)
![Screenshot9](images/Capture18.PNG)

## D.4) Work Instance 4: 

![Screenshot10](images/Capture19.PNG)
![Screenshot11](images/Capture20.PNG)

# Section E: Commit Hisotry Screen shos showing the GitHub repository commits, Show Code tree

# Section F: Demonstrate ProjectCreate YouTUBE video and give link in this section

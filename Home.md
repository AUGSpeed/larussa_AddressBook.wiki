# Section A:

## A.1)State of System:

All parts of this assignment are functioning, as far as I know. I never found uses for the get methods in Address Entry, though. Other than the getLastName method, the rest are not used.

## A.2)List of Classes: with brief desciption of purpose, discuss any data structures/algorithms used their efficiency in relation to the main operations of our menu - loading, addition, removal, find, listing, saving. Use O(n) terminonlogy where n is the number of entries.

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



# Section D: Working Screenshots: screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:
## D.1) Work Instance 1: Read in entries from database followed by listing. The database must contain a minimum of 5 addresses. Place screenshots of database table and output shown in GUI of program here.

## D.2) Work Instance 2: immediately following D.1 do an addition of new AddressEntry object followed by a listing
Show result in ADRESSBOOKENTRY database table.
Place screenshots of UPDATED (has a new entry) database table AND output shown in GUI of program here.

## D.3) Work Intsance 3: immediately folllowing D.2 do a removal of a entry followed by a listing
Place screenshots of UPDATED (has removed an entry) ADDRESSBOOKENTRY database table AND output shown in GUI of program here.

## D.4) Work Instance 4: immediately followin D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.
Place screenshots of each find here.


# Section E: Commit Hisotry Screen shos showing the GitHub repository commits, Show Code tree

# Section F: Demonstrate ProjectCreate YouTUBE video and give link in this section

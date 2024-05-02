![UML Class Diagram](https://github.com/nmsu-cs/project-50-diego/assets/123414455/247d279a-7e3f-43cf-8aea-74f075046f17)

- The major classes in our program are 'Card', 'Deck', and 'CSVHandler'. Almost every "panel" class accesses the same objects of type
'Deck' and 'CSVHandler'.
- When the program launches, 'Deck' and 'CSVHandler' objects are created, which contain all the data for the flashcards being used.
- The 'Deck' object used throughout the program contains a sequence of 'Card' objects. Each of those 'Card' objects contain term and
definition data.
- The 'CSVHandler' object allows us pull data from the embedded CSV file, as well as save data from the current 'Deck' object to the 
embedded CSV file. 
- The program has three main screens: the launch screen, the view deck screen, and the edit deck screen. Each of these screens is held in a JFrame object, with the contents of the screens held in a JPanel object within the JFrame. 
- Each frame class is a subclass of JFrame, and each panel class is a subclass of JPanel. 
- Many panel classes have their corresponding JFrame object passed as an argument to the panel class constructor, to be saved as a private field. The frame classes contain methods that are called by their corresponding panel objects, using the saved frame objects. 
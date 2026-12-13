LibraryManager
Ion Blake A. Yap-G7

Description
Features

• Manage books and magazines inside a table view by adding, editing, deleting, searching, and resetting search filters.

• Track item availability and borrower names across borrow and return actions.

• Check user inputs—such as mandatory fields and numeric year values—and display clear alerts when entries are invalid or nothing is selected.

• Import and export data as a CSV file via the File menu, close the app from the menu bar, and sort rows by clicking column headers.

How to Run

Load the project directory into IntelliJ IDEA and verify that a valid JDK is configured in the project settings.

Execute LibraryConsoleTest first to inspect console output from the Library methods.

Launch MainFrame to open the desktop window and interact with the UI.

Reflections
Developing this library application helped me connect object-oriented principles to a live Java Swing interface. I began with the core classes, though finding the right place for input validation took plenty of trial and error.

The table component posed the biggest challenge. Sorting or filtering rows threw off the selected row index relative to the underlying data, so I had to resolve selections by item ID and refresh the table model after changes. Handling bad inputs—like blank fields or invalid years—also required clear feedback so actions like editing or borrowing would not silently fail. Separating data logic from UI code proved worthwhile in the long run, even when it felt like extra overhead early on.

Running console tests on Library before building the GUI surfaced issues early, while CSV persistence with exception handling showed how to preserve records across sessions. Making regular Git commits inside IntelliJ kept the codebase organized toward the finish line. Encapsulation guided me to keep fields private with validation inside methods, inheritance let Book and Magazine extend LibraryItem, polymorphism allowed uniform item handling in the library, and abstraction defined core contracts. Even so, edge cases still needed attention, and a few details remained rough by the final build.
Welcome to the Homunculus wiki!

# ViewModel Properties Exposed To The View
* Information for the Title area.
* The list of splits. Will this be text only? That could work for counts, but what about binary Yes/No? Can a View take raw data from the ViewModel and create its own representation, or is the View dumb and it just displays in a particular location what the ViewModel gives it?
  * Each item will be a string, as that seems to be the easiest way to do it.
  * The ViewModel is responsible for formatting the strings. For example, the "PB" string will be a number followed by another number in parentheses. Otherwise, there would need to be two properties (one for each number) plus the View would have to explicitly place the parentheses symbols.
  * The names of the property for the list of items is SplitList. It is a List of type SplitVM.
  * The properties of SplitVM are all strings. They are named:
    * SplitName
    * CurrentValue // change this to NowValue???
    * DiffValue
      * This is equal to the PB number minus the current number (thus, positive means worse and negative means better).
    * PbValue // this is a string with format ## ( ## )
      * The first number is the PB number of failures for this split.
      * The second number is the cumulative number of failures for the PB run.
  * What about the "daily PB"?
    * Use a star at the end of the row? It seems like it would be easy to add an icon at the end of the row.
    * Or do something else?
    * Allow the user to customize this?
* Do the interaction buttons (i.e. success, failure) need properties, or are they assumed to always exist in a certain manner?
* How does the timer work? Who is updating the timer? Is it the ViewModel that is constantly changing the property, and the View automatically updates every time it changes? Or is there more work that needs to be done in the View or the ViewModel?

# ViewModel Methods Exposed To The View
* SuccessProc()
  * Indicates that the current split was successful.
  * The next split in the list becomes the new current split.
  * If there is no next split (i.e. the final split is successful) then the run will be marked complete.
    * **TODO: What does this mean?**
  * If there are no splits defined, then this method will throw an ArgumentOutOfRangeException.
* FailureProc()
  * Indicates that a failure occurred during the current split.
  * The failure count for the current split will be incremented.
  * If there are no splits defined, then this method will throw an ArgumentOutOfRangeException.
* SetSplits(string)
  * Provides the list of splits, formatted as a single string with splits separated by a newline character.
  * Empty (i.e. composed of all whitespace characters) splits will be ignored.
    * This means the caller doesn't need to implement a check for this, making it simpler.
  * A string with no splits is allowed. This will clear out any existing splits.
    * It is the responsibility of the "start run" logic to enforce the rule that there must be at least one split before starting a run.
    * null is also allowed and is treated the same as an empty string.
  * **TODO: What happens when splits are changed? Start over? Try to identify changes and incorporate them?**

# Other Controls
* Failure button
  * Clicking this causes the CurrentValue of the current split to increment by 1.
  * Where is the callback method?
  * Who keeps track of the current split?

# Model
* Constructor
  * Automatically open the last file used?
  * Create a new DataSet with schema if no file opened?
* CreateChallenge()
  * In: ChallengeName [string]
  * In: Splits [list of Split objects]
  * Adds a row to the Challenges table.
  * Adds rows to the Splits table.
* GetChallenges()
  * Return: List of challenge names [List of string objects]
  * Returns a list of all the challenges in the database.
* GetSplits()
  * In: ChallengeName [string]
  * Return: The splits for the challenge [list of Split objects]
* CreateNewRun()
  * In: ChallengeName [string]
  * Return: Default split values [list of int objects]
  * Adds a row to the Runs table.
  * Adds rows to the Count table, one for each Split in the Challenge, related back to the Run.
  * Returns a list of integers that the caller can use for the run. Every element is set to -1 so that the caller knows that the run hasn't started yet.
    * Why do this? How does it make things easier for the caller? They already know how many splits there are (because they called GetSplits in order to display them to the user) so allocating a list of ints for themselves is not a burden.
* GetRuns()
  * In: ChallengeName
  * Return: The split values for each run [list, each element is a list of int objects]


# Use Case: Editing Splits - Method 1
* The user clicks the Edit Splits button.
* The Edit Splits window is displayed. It is populated with the current splits, one on each line of a basic text box.
* The user types in the text box and moves things around, using the standard text editing commands.
* The user clicks the Done button when they are finished editing the splits and they want to accept the changes.
* The user clicks the Cancel button in order to reject all changes that have been made.
  * The Close Window button can also be used for the same purpose.
* The Edit Splits windows disappears. The Main Window is updated if the splits have changed.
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

# Other Controls
* Failure button
  * Clicking this causes the CurrentValue of the current split to increment by 1.
  * Where is the callback method?
  * Who keeps track of the current split?
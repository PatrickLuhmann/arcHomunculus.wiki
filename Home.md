Welcome to the Homunculus wiki!

# ViewModel Properties Exposed To The View
* Information for the Title area.
* The list of splits. Will this be text only? That could work for counts, but what about binary Yes/No? Can a View take raw data from the ViewModel and create its own representation, or is the View dumb and it just displays in a particular location what the ViewModel gives it?
* Do the interaction buttons (i.e. success, failure) need properties, or are they assumed to always exist in a certain manner?
* How does the timer work? Who is updating the timer? Is it the ViewModel that is constantly changing the property, and the View automatically updates every time it changes? Or is there more work that needs to be done in the View or the ViewModel?

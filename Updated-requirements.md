US03.01.01 amended.

A claim may have no tag.

This keeps the edge cases simpler and does not force an end user to use tags if they don't want to. Tag enthusiasts can give each claim one or more tags on their own.


--------------------------------------------------------

**by Ken Wong - Thursday, 12 February 2015, 2:57 PM**

A use case can have multiple triggers.

However, the triggers mentioned are more user interface design dependent than they usually are for a requirements description. The user interface is apt to change (and possibly different for another platform), so you can leave that detail for the storyboards, and just say "Claimant initiates claim deletion for a claim" as the trigger.

--------------------------------------------------------

 **by Joshua Campbell -  20 February 2015**


* Some use cases missing...
* Some tests test model only. There are a few UI tests but they seem
incomplete. Please add acceptance tests (UI tests) that follow the
Requirements.
* Some tests do not follow the use case, or only test 1 step.
* Please put your code into a testing project with .java files.


* Need to assign individual team members and individual start/end
dates to each use case!


* Some items missing citations.
* Some domain terms missing (such as: travel). Please read over your
requirement specification looking for nouns which need to be defined.

--------------------------------------------------------

**by Joshua Campbell -  3 March 2015**

*It doesn't make sense why you have the same routines twice in both the
model and controller. For example, you have addItem() in both the
controller and the claim model.

*You are still missing some multiplicities.
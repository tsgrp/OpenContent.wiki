All OpenContent code is run through FindBugs, an awesome Java code analysis tool.  Running FindBugs against all OC code is a requirement for merging into trunk, but developers can use it as well to catch issues early.

## Overview
FindBugs analyzes project code and tries to find potential bugs just by looking at the logic.  From what we've seen so far, it finds some pretty amazing stuff.  It will categorize bugs into different Ranks (Very Scary, Scary, Troubling, Of Concern) and Confidence levels (High, Normal).  It also includes a FindBugs perspective where you can easily see only items that have bugs and group them however makes sense to you.

Part of the standard OpenContent code review is to ensure that no new code is committed to OC trunk with a bug level of 'Scary' or higher.  In rare circumstances, we'll allow Scary code with a comment explaining why it's not really an issue.  There are still (as of June 2014) a few Scary items that we'll have to address over time.

## Installation
### Eclipse
To install FindBugs in eclipse, simply go to the Eclipse Marketplace, search for FindBugs and install it.  Restart Eclipse.

### IntelliJ
Talk to Bowen.  Just kidding, it should be pretty straightforward.  IntelliJ shoots lasers and makes you breakfast, right?

## Running FindBugs
Note - instructions below are for Eclipse.  The flow should be similar for IntelliJ.

Using FindBugs is simple:

1. Write some code.
1. Right click on the project and choose FindBugs and then the Find Bugs sub item
  - Screenshot here
1. After FindBugs runs, make sure there are no markers by the code you wrote.  Markers will look like this:
  - Screenshot here
1. Check the FindBugs perspective to see if there's anything else FindBugs found that you should address.  See below for more information on the FindBugs perspective.

It is possible to automatically run FindBugs continuously if you'd like, however YMMV regarding performance.

screenshot here

## Using the FindBugs Perspective
The FindBugs perspective can be helpful because it only shows projects in your workspace that have potential issues.  It can be helpful to group projects using the down triangle in the Bug Explorer:

screenshot here

For OC, I like to filter using the settings above.  That way, I can be sure that my project doesn't have any 'Scary' or 'Very Scary' bugs.

If you do have a bug to fix, check out the Bug Info and Bug Reviews tabs.  They can provide very helpful information as to why the code could have a potential issue as well as possible fixes.

screenshots here
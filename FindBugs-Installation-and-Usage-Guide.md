## Overview
FindBugs is an IDE plugin that analyzes Java code and tries to find potential bugs just by looking at the logic.  From what we've seen so far, it finds some pretty amazing stuff.  It will categorize bugs into different Ranks (Very Scary, Scary, Troubling, Of Concern) and Confidence levels (High, Normal).  It also includes a FindBugs perspective where you can easily see only items that have bugs and group them however makes sense to you.

Part of the standard OpenContent code review is to ensure that no new code is committed to OC trunk with a bug level of 'Scary' or higher.  In rare circumstances, we'll allow Scary code with a comment explaining why it's not really an issue.  There are still (as of June 2014) a few Scary items that we'll have to address over time.

## Installation
### Eclipse
To install FindBugs in eclipse, simply go to the Eclipse Marketplace, search for 'FindBugs' and install it.  Restart Eclipse.

#### If you can't find FindBugs in Eclipse Marketplace...
You can install FindBugs manually.

1. Click Help -> Install New Software
1. Click Add, enter in name of your choosing and for location enter: http://findbugs.cs.umd.edu/eclipse
1. Select your new entry in the Work with field.
1. Select the FindBugs checkbox below and click Next.
1. Accept and Finish.

### IntelliJ
Talk to Bowen.  Just kidding, it should be pretty straightforward.  IntelliJ shoots lasers and makes you breakfast, right?

## Running FindBugs
Note - instructions below are for Eclipse.  The flow should be similar for IntelliJ.

Using FindBugs is simple:

1. Write some code.
1. Right click on the project and choose FindBugs and then the Find Bugs sub item
  - ![Running FindBugs](https://raw.githubusercontent.com/tsgrp/OpenContent/master/wiki-images/findbugs%20run.jpg)
1. After FindBugs runs, make sure there are no markers by the code you wrote.  Markers look like little bugs in the left gutter.  Scary and Very Scary bugs are red, everything else is yellow.
  - ![FindBugs Marker](https://github.com/tsgrp/OpenContent/raw/master/wiki-images/findbugs%20marker.jpg)
  - ![FindBugs Marker Hover](https://github.com/tsgrp/OpenContent/raw/master/wiki-images/findbugs%20hover.jpg)
1. Check the FindBugs perspective to see more information about your bug and if there's anything else FindBugs found that you should address.  See below for more information on the FindBugs perspective.

It is possible to automatically run FindBugs continuously if you'd like, however YMMV regarding performance.

![FindBugs Auto-run](https://github.com/tsgrp/OpenContent/raw/master/wiki-images/findbugs%20auto%20run.jpg)

## Using the FindBugs Perspective
The FindBugs perspective is helpful because it only shows projects and files in your workspace that have marked bugs.  It can be also be helpful to group projects using the down triangle in the Bug Explorer:

![FindBugs Perspective Grouping](https://github.com/tsgrp/OpenContent/raw/master/wiki-images/findbugs%20perspective%20grouping.jpg)

For OC, I like to filter using the settings above - first by project, then by rank.  That way, I can be sure that my project doesn't have any 'Scary' or 'Very Scary' bugs.

If you do have a bug to fix, check out the Bug Info tab, which can provide very helpful information as to why the code could have an issue as well as possible fixes.

![FindBugs Bug Info](https://github.com/tsgrp/OpenContent/raw/master/wiki-images/findbugs%20bug%20info.jpg)
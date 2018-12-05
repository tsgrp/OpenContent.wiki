## README
Before starting development, read this quick page to be up to date on the process for starting and finishing a project using any of TSG's products.

## TSG Design Approach for OCMS
### A short explanation of our approach to OCMS design - very important
There are two general approaches to building a webapp - View-Model (VM) and View-View Model-View (VVMV). The basic idea is that the model in both is the information needed by the application (like a config) and the view is how that information is displayed to the user. Depending on the use case, a user can do something to the view that changes the model. That is all there is to a VM approach. 

The VVMV approach adds a middle man, a view model, which is used to communicate between the two. The argument for this extra layer is for when more complex logic is needed to display the model’s information correctly to the view, or there is logic that needs to be done when a user updates the model through the view.

To implement the above paradigms, TSG/OCMS uses Backbone which provides us with views, models, and other stuff (collections, routers, etc). 

What happens in a general sense, is that when a model changes, we want the view to be updated, and if the user does something to the view, we want to update the model. This is where knockout/knockback comes in. Instead of forcing us to write code that checks for changes on the view and the model and then write code to handle those, and then update the model/view, knockout abstracts that all away. So, if the user changes something (types in a box, selects something from a dropdown, clicks a button, etc), knockout captures that and updates a variable on the view model. It works the other way as well. If, in the code, we set the value of a knockout variable (observable), it automatically updates just what needs to be updated in the view.

Knockback takes this a step further. It allows you to tie an observable directly to our backbone model, so the model gets updated immediately, instead of having an intermediate step of an extra variable in a view model.

So, based on the above, TSG built the original OCMS 2.0 using knockout and knockback. In the beginning, OCMS was small and relatively simple. It has since grown into a beast - very complex and very tangled. Because of how knockout/knockback abstract away some complex logic, we end up with views reloading when we don’t want, models changing when we don’t expect them to, and mystery errors pop up.

We’ve slowly been working on taking all this out of OCMS,and moving towards a simpler, more direct View/Model paradigm. This gives us more granular control over what happens to our view and models, and eliminates a lot of the mystery that was introduced with knockout and knockback. Moving forward, any new view made should not use knockout or knockback, and we should actively be trying to remove this code whenever possible.

## Guidelines for committing to SVN
* Include a keyword in ALL CAPS of what module or action you were working on, i.e. ```BULK UPLOAD``` or ```RECENT OBJECTS DASHLET```
    * If you’re working on client-specific code, make sure the client name is the first keyword, i.e. ```MYCLIENT CUSTOM ACTION```
* Include a message describing the issue and what you fixed.
    * This is required. Duplicate info from the github issue if necessary. Don’t rely on people to click on a github link.
* Include a link to the github issue if applicable.
* Include your code reviewer.
* Only committed the files related to the specific issue/bug fix. That way code can easily be reverted if there are any issues.

Example:
```
BULK UPLOAD - Properties from the parent folder were not getting inherited to child 
documents. Updated to autofill document properties based on parent's properties.

Fixes issue https://github.com/tsgrp/hpi/issues/00000

FileA.js - Changed x,y,z 
FileB.js - Changed a,b,c

Code Reviewer: John Doe
```

When merging, be sure to click the 'Recent messages' button in Tortoise.  This will automatically pull comments for all of the revisions you're merging in.  In the example below, everything below the first line was automatically pulled in by Tortoise:

```
MERGE - updates from 2.2beta2 tag:

Merged revision(s) 9674 from tags/REL_v2.2beta2:
CREATE WIZARD FORM - update to register all action beans.  Otherwise, this action doesn't show up as a possible action on stage config.
```

## Feature Branches
Before starting any development, be sure you understand the types of changes that are being made to a product.   

#### If you are making the following types of changes/updates, you can make them directly in the trunk:
* Configuration only code - ex: starting a client project and creating a project folder/overlays for them
* Small Bug Fix - one or two files that are limited in scope and have a low risk of breaking anything you are unfamiliar with. Once you have made your fix, you must perform the following BEFORE committing your code:
    * write a unit test script (for OCMS, you cannot commit code that brings down the coverage percentage)
    * have your code reviewed by an analyst or tech arch (even if you are an analyst or tech arch)
    * have an inline high level javadoc/docco describing what your update was and why it was made

#### If the updates you are making do not fit the criteria above:
* You will need to create or participate in a "feature branch" off of the trunk and do your development in the branch. This should be brought up in the weekly product meeting to determine if there is already a feature branch in process that should be used instead of a new branch. Once development is finished for this "feature" the following MUST be completed BEFORE merging the feature branch back to the trunk:
    * write unit test scripts for each of the new features being added
    * have your feature reviewed by an analyst or tech arch (even if you are an analyst or tech arch)
    * have an high level javadoc/docco describing what the new feature is and its basic functions/methods work
    * Fill out the following form: https://docs.google.com/a/tsgrp.com/forms/d/1p_jcM3k1HKAOWBO12DxS7ojQd8CthT66GlDHDvEJNQQ/viewform

## SVN Branching of Client Projects
* A client UAT branch should optionally be made when a client goes into their UAT (not before). When bugs are identified during the testing, the bug fixes should be made to both the UAT branch AND the trunk AS SOON AS THE BUG IS FIXED. Once you have made your fix, you must perform the following BEFORE committing your code back to trunk:
    * write a unit test script (for OCMS, you cannot commit code that brings down the coverage percentage)
    * have your code reviewed by an analyst or tech arch (even if you are an analyst or tech arch)
    * have an inline high level javadoc/docco describing what your update was and why it was made
* Once the client has completed their testing and is releasing, a TAG should be made from their UAT branch with the client name and a version of the release. No code should ever be commit to this tag.


![merge](https://trello-attachments.s3.amazonaws.com/508eacfa281083421f01140b/527a6b8c2591d47046005136/84b6418c1b4932d6c33d952ac0491559/upload_2013-11-06_at_1.43.32_pm.png)
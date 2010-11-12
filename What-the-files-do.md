##How it works and what all the files do##
Add-Art works with "AdBlockPlus":http://adblockplus.org  

* In artbanners.js our code makes a request for the AdBlockPlus object, then we parasite on it by substituting our  function "shouldLoad" for ABP's old "shouldLoad" function.  
* Our new function first calls the old ABP "shouldLoad", which does the heavy lifting of finding out if an object is an ad or not.  
* If the object is an ad we then kick into our art substitution code.
** We generate a random number.
*** This happens once per object rather than once per page.  Moving this to the page level is key to fixing Ticket [*22].
** We find images in our stuff that matches the dimensions of the object.
** We pick a random image from the best-dimension-matching images using the random number we picked earlier.
* Code returns and firefox functions as normal.


##Useful Files in the extension##

### Extension building ###
Put this file in the main extension folder, and make sure that the name of the main folder is "extension-name". It generates the extension with only one mouse click.
http://www.tobi-x.com/temp/build.bat (win/pc)

### Artbanners.js ###

\trunk\artbanners\components\artbanners.js

This is the file that provides the hook into ad block plus.  We replace one of their hooks with one of ours.  I suspect we may be able to grab a different page level hook on  abp to roll the dice for a single gallery source per page.

### addart.xml ###

\trunk\artbanners\chrome\content\addart.xml

Provides the current actual function to load one of our images instead of the ad image.

### scripts.xml and script_wrapper.js ###

These provide hooks to replace text only ads like google ad-sense with pictures.

###Helpful Links###
* "Building an Extension":http://developer.mozilla.org/en/docs/Building_an_Extension*Test
* "Setting up extension development environment":http://developer.mozilla.org/en/docs/Setting_up_extension_development_environment



##mistakes we made##
* created the Add-Art site in Drupal when we didn't have core developers who were really familiar with it.
* released on mozilla addons sandbox and didn't know we couldn't update. User base went up, then down.  Seems to have worked out now.
* freaked out over the changes in FF3 and so far... there's been no problems. (fingers crossed)
* ok that was wrong.  FF3 was a problem.  We should have put it on rent-a-coder sooner.
* Hired the wrong developers.  3 developers have tried to start the project but don't get very far because of other jobs. 
** Didn't look for developers outside network of friends.  Friends have jobs and are more likely to say yes because they want to help, even though they may not have enough time.
* didn't break tasks into easier to accomplish parts, such as "fix this script" or make this 1 improvement. Instead explained the whole project.
** related with above, made a dumb mistake.  Tried to accomplish the end result from the beginning instead of scaling up.  For example, wanted first version of the plugin to load images from a server instead of starting smaller by having images load locally.




###Greasemonkey code for harnessing Mozilla preferences###

"prefmanager.js":http://greasemonkey.devjavu.com/browser/trunk/src/chrome/chromeFiles/content/prefmanager.js

This would be useful for choosing a new artist on each page load, sequentially instead of randomly. Also it would be useful for keeping track of when you last checked the server for new images.
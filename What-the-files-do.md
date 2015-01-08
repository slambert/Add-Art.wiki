##How it works 
Add-Art works with [AdBlockPlus](http://adblockplus.org)

* In artbanners.js our code makes a request for the AdBlockPlus object, then we parasite on it by substituting our  function "shouldLoad" for ABP's old "shouldLoad" function.  
* Our new function first calls the old ABP "shouldLoad", which does the heavy lifting of finding out if an object is an ad or not.  
* If the object is an ad we then kick into our art substitution code.
** We generate a random number.
*** This happens once per object rather than once per page.  Moving this to the page level is key to fixing Ticket [*22].
** We find images in our stuff that matches the dimensions of the object.
** We pick a random image from the best-dimension-matching images using the random number we picked earlier.
* Code returns and firefox functions as normal.


###Helpful Links###
* "Building an Extension":http://developer.mozilla.org/en/docs/Building_an_Extension*Test
* "Setting up extension development environment":http://developer.mozilla.org/en/docs/Setting_up_extension_development_environment

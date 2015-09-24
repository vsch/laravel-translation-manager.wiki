
The instructions on how to do this are not yet complete but you can also see how the index.blade.php fine, in the package's `resources/views` directory, generates buttons from `a` links and in forms.  

While in In-Place-Edit mode the translator will return a link instead of the translated text. The link is identical to one used to edit translations on the translations page. Therefore your pages will need to have the required stylesheets and supporting js files added.  

Additionally, areas where translated text cannot contain html have to be addressed. For this there are other functions which are identical to trans(), choice(), etc. but ignore the in-place-edit mode. Yet others,  will only produce output when in this mode so that you can display links for translations which would otherwise be inaccessible for in-place edit mode. 

This is what happens when you select this mode in the translations page, you suddenly see a lot of links for editing translations which were not there before. These translations are used during normal utilization of the page but are not exposed until a condition or an operation requires it. However, for in-place-edit mode they are made available so that all translations relating to an elment of the the page can be edited.


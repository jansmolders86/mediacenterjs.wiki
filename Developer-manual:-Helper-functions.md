# Developer manual: Helper functions

Several helper functions are at your disposal so you don't have to reinvent the wheel every time you write something for MediacenterJS.

The following are an explanation of the helper functions available. These functions are all stored in the /lib/ folder. 

## Utilities /lib/utils

### Ajax calls

**Include:** 

    var ajax_utils = require('../ajax-utils');

**Utilize:**

    ajax_utils.xhrCall(apiUrl, function(response) { ... }); 

**Parameters:**

   * URL for AJAX GET.
   * Callback

**Result:**
  
Data served by call.

### File retrieval

**Include:** 

    var file_utils = require('../file-utils');

**Utilize:**

    file_utils.getLocalFiles(PATH, FILETYPES, function(err, files) { ... });

**Parameters:**

   * PATH on disk
   * Filetypes needed to be retrieved
   * Callback

**Result:**

  An object with arrays consisting of:

      'href': filePath, 'dir': rootdirectory, 'file': file.name 
 

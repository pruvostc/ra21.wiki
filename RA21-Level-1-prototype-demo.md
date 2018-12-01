# RA21 Level 1 prototype demo

## Try it:
To implement Level 1 the following code sample can be used. A full demo is available at [http://crispy-snippets.appspot.com/ra21/](http://crispy-snippets.appspot.com/ra21/).
Note: You will need to visit the [Discovery Service demo](https://nightly.pyff.io/role/idp.ds?entityID=https%3A%2F%2Fsciencedirect-ra21.mnt.se%2Fshibboleth&return=https%3A%2F%2Fsciencedirect-ra21.mnt.se%2FShibboleth.sso%2FLogin%3FSAMLDS%3D1%26target%3Dss%253Amem%253A7ca61fa0f0474f244edb76d6ebbccbcdee4e0b81b492791f721ce8b26804fc70) to setup some initial institution in order for it to appear in the Level 1 prototype.

## code sample:

```
&lt;div id="demo"&gt;&lt;/div&gt;
...
<!-- cross-storage entityID discovery - start -->
<script type="text/javascript" src="../js/cross-storage/es6-promise.auto.min.js"></script>
<script type="text/javascript" src="../js/cross-storage/client.js"></script>
<script type="text/javascript">
  /**
   * Constructs a WAYFLess URL
   * @param {String} entityId
   *   entityID value
   * @return {String} url
   *   WAYFLess URL as a string
   */
    function getWayfLessUrl(entityId) {
	    return "https://auth.elsevier.com/ShibAuth/institutionLogin?entityID="
	      + encodeURIComponent(entityId)
	      + "&appReturnURL=http%3A%2F%2Fwww.sciencedirect.com%2Fscience";
    }
 
    var storage = new CrossStorageClient('https://nightly.pyff.io/storage/', {
        timeout: 20000,
        frameId: 'storageFrame'
    });
    
    storage.onConnect()
    .then(function() {
      return storage.get('pyff_discovery_choices');
    }).then(function(res) {
      //console.log(res); // ['foo', 'bar']
      
      // Parse the results
      var myObjects = JSON.parse(res);
      for (i in myObjects) {
    	obj = myObjects[i];
    	document.getElementById("demo").innerHTML += "" 
    		+ "<a href=\"" 
    		+ getWayfLessUrl(obj.entity.entityID) 
    		+ "\">"
        	+ "<img width=\"50\" height=\"50\" src=\"" 
    		+ obj.entity.entity_icon
    		+ "\"/> "
    		+ obj.entity.title 
    		+ "</a>";
      }
    })['catch'](function(err) {
      console.log(err);
    });
  </script>
<!-- cross-storage entityID discovery - end -->
```
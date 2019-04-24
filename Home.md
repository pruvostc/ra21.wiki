Welcome to
# Resource Access for the 21st Century (RA21)
![RA21 - Resource Access for the 21st Century Image](https://github.com/pruvostc/ra21/blob/master/WebContent/L2prototype/images/ra21-img_3485.png)
## Background
Publishers, libraries, and consumers have all come to the understanding that authorizing access to content based on IP address no longer works in today’s distributed world. The RA21 project hopes to resolve some of the  fundamental issues that create barriers to moving to federated identity in place of IP address authentication by looking at some of the products and services available in the identity discovery space today, and determining best practice for future implementations going forward. (<a href="http://ra21.org" target="blank">read the full story on RA21.org...</a>)
## Overview
The code in this repository focuses on "RA21 - P3W (Privacy Preserving Persistent WAYF: i.e. Where Are You From?)". In brief, it is about remembering and preserving the institution the user last selected to sign-in. It provides a mechanism for each of the participating websites to discover the user's institution, so that the user journey on each of these site no longer requires the user to figure out how to sign in through their institution using their federated institutional identity system to access the content that their institution is entitled to on this website. This is a process which often is not obvious to the end-user, and is made difficult because of the differences in layout and implementation on each website. The code in this prototype implements a button which reads 'Check Access' (this can be customized) when the user has not yet identified themselves as part of an institution - sending the user to a central discovery service in order to do so - or reads, '<name of the user's institution>' to let the user directly sign in through the previously remembered institution. As a result, the user only has to perform a single click on a very recognizable standard button across all websites they visit in order to gain access, making the user's life a lot easier.

This project contains code for the '**Level 2 prototype**':
1. A demo HTML page demonstrating how to integrate with the central storage system
1. The 'Zoid Component'++ which can be invoked for display in the HTML page which needs to highlight the remembered institution to its user.

### Sample HTML (main page - index.html) to integrate with the zoid component using an iframe:
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>L2 Prototype RA21</title>
  </head>
  <body> 
		<div>Hello world of RA21</div>
		<div><iframe frameborder="0" scrolling="no" id="componentframe" src="frame.html"></iframe></div>
  </body>
</html>
``` 
### Sample HTML (the iframe source file - frame.html) to integrate with the zoid component:
```
<!DOCTYPE html>
<head>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/bootstrap-material-design/4.0.2/bootstrap-material-design.css" />
    <link rel="stylesheet" href="index.css" />
    <script src="zoid.min.js"></script>
    
    <!-- Below is the location of the findinstitution.js script, which is part of the zoid component.
    This could be located anywhere, but maybe is best fetched from the location of the component itself defined under  
    the 'env:' definition which is linked to the url where to load the component from. This would avoid confusions.-->
    <script src="http://crispy-snippets.appspot.com/ra21/z-component/js/findinstitution.js"></script>
</head>
<body>
    <div id="container"></div>
    <div id="result"></div>
    <script>
        // Render the component
        MyFindInstitutionComponent.render({

        	// environment where to load the component from (current options are 'local' or 'live')
        	env: 'test',
        	
            // discovery service URL
            dsURL: 'https://nightly.pyff.io/role/idp.ds?entityID=https%3A%2F%2Fsciencedirect-ra21.mnt.se%2Fshibboleth&return=https%3A%2F%2Fsciencedirect-ra21.mnt.se%2FShibboleth.sso%2FLogin%3FSAMLDS%3D1%26target%3Dss%253Amem%253A7ca61fa0f0474f244edb76d6ebbccbcdee4e0b81b492791f721ce8b26804fc70',
            // application return URL
            returnURL: 'http://www.sciencedirect.com',
            // colour of the button
            //boxColor: '#3cba54',
            boxColor: 'blue', // default
            // Default institutionalIcon
            DefaultInstIcon: '../images/panth2.png',
            // Default Text to show when nothing is found in the local storage
            DefaultText: 'Check Access2',
            
            // action when the button 'institution name' is clicked
            onInstitutionClicked: function(entityID) {
                console.log('User selected entityID:', entityID);
                if (entityID != "") {
                	//document.querySelector('#result').innerText = entityID + ' Selected!';
                	window.top.location.href = getWayfLessUrl(entityID);
                } else {
                	// default to visiting the discovery service 'Check Access'
                	// document.querySelector('#result').innerText = 'Visit the discovery service!';
                	window.top.location.href = getWayfLessUrl(entityID);
                }
            }
        
        }, '#container');
    </script>
</body>
```
Try it yourself here: [Level 2 prototype demo](RA21--Level-2-prototype-demo)

++ Daniel Brain, a cross domain component toolkit, https://medium.com/@bluepnume/introducing-xcomponent-seamless-cross-domain-web-components-from-paypal-c0144f3e82bf, Nov 27 2016.
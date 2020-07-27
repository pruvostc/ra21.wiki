

## 1. Download the HTML sample for the Client:
<a href="https://github.com/pruvostc/ra21/blob/master/resources/L2prototype.zip">[RA21 - Level2 client sample]</a>

## 2. Testing the prototype:
1. Extract the content of the zip file downloaded above
1. Use a web browser like Chrome or Firefox and open the **index.html** file found at the root level

![RA21 - Level2 no institution set Image](https://github.com/pruvostc/ra21/blob/master/resources/NoInstSet.png)


## 3. Simulating setting up an institution in another domain:
For this, you will need to store information corresponding to an institution in an external domain where the Level 2 prototype component has been deployed. The downloadable prototype works with the appspot.com domain. So, you will need to run the bookmarklet below on a page in that domain.
1. first install the <a href="https://bookmarkify.it/12015" target="_Blank">bookmarklet<a> (see below)
1. second visit my page on <a href="http://crispy-snippets.appspot.com">crispy-snippets.appspot.com</a> for example (this is where I have hosted the z-component that facilitates exchanging cross-domain information)
1. finally run the bookmarklet when you are on my page or any page in the appspot.com domain. (This will setup 'Elsevier OpenAthens' as the remembered institution in the appspot.com domain) _<<< this is what simulate a user selecting an institution in the central discovery service._

***
_(content of the bookmarklet)_

`javascript:(function%28%29%7BlocalStorage.setItem%28%27pyff_discovery_choices%27%2C%27%5B%7B"last_refresh"%3A1543584799063%2C"last_use"%3A1543584799063%2C"use_count"%3A1%2C"entity"%3A%7B"entity_icon"%3Anull%2C"descr"%3A"RA21%20Elsevier%20OpenAthens"%2C"title"%3A"RA21%20Elsevier%20OpenAthens"%2C"geo"%3A%7B"lat"%3A"7.79096639999999"%2C"long"%3A"-122.394737"%7D%2C"auth"%3A"saml"%2C"scope"%3A"2424553.elsevier.com%2C12754932.elsevier.com%2C70198047.elsevier.com"%2C"entityID"%3A"https%3A%2F%2Fidp.elsevier.com%2Fopenathens"%2C"type"%3A"idp"%2C"hidden"%3A"false"%2C"entity_id"%3A"https%3A%2F%2Fidp.elsevier.com%2Fopenathens"%7D%7D%5D%27%29%3B%7D) ()`
***
## 4. Reloading to check that the remembered institution in another domain is found:
Simply reload the index.html file loaded in your browser in step 2 above. You should then see the remembered institution in the button and be able to sign-in straight via this institution.
![RA21 - Level2 institution set Image](https://github.com/pruvostc/ra21/blob/master/resources/InstSet.png)

## 5 Deleting the remembered institution
Clean-up... For this purpose, you need to delete the remembered institution from the browser local Storage. There are different ways of proceeding. The goal is to empty the key 'pyff_discovery_choices' from the local Storage in the targeted domain.

I am using a browser extension for this:

e.g. For Chrome: <a href="https://chrome.google.com/webstore/detail/html5-storage-manager-all/giompennnhheakjcnobejbnjgbbkmdnd?hl=en">HTML5 Storage Manager All in One</a>

e.g. For Firefox: <a href="https://addons.mozilla.org/en-US/firefox/addon/cookie-quick-manager/">Cookie Quick Manager</a>

If you have some Developer tools you are familiar with on your browser, you should be able to find the key in the local storage of your web browser and delete it in the domain you set it up. (you can read more about this <a href="https://www.ghacks.net/2015/02/05/how-to-clear-web-storage-in-your-browser-of-choice/">here...</a>)

## 6. Recent developments
Since it was made available, the initial proof of concept (the above prototype) has been taken further by the RA21 team and the most recent samples are available at [https://seamlessaccess.org](https://seamlessaccess.org/)

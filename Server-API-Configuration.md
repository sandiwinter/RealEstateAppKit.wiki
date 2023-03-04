## Real Estate Agency Script API

**Install php api received in package folder script_api on your server**


## WordPress API

Install wanted official theme like NexProperty or other from here:

https://wordpress.org/themes/author/listingthemes/

**Install plugins received in package folder wp_plugins_api named:**

* wdk-api
* wdk-favorites

We build custom API for Wordpress contained in wdk-api plugin, cooming with mobile app package.

WordPress already support REST API, we added our custom api calls for app needs.

Details about standard wordpress rest api: https://developer.wordpress.org/rest-api/using-the-rest-api/

sometimes api url /wp-json/ may not work, usualy this is because of permalink config, so try change permalink to "Post name"

Also check if your rest api is not disabled in wp-config or by some plugin

Request output you can see in Browser or using Postman app
API details:

example request url in our case when website domain is https://app.wpdirectorykit.com/:

https://app.wpdirectorykit.com/wp-json/wp/v2/wdk-listing
## Real Estate Agency Script API

**Install php api received in package folder script_api on your server**

PHP 7.4 is required for API

We suggest to make ci4_api folder inside your script root like:

![image](https://user-images.githubusercontent.com/2854469/222907013-fab4af40-b44a-4ed2-8a5f-746790a37518.png)

and extract all files into this folder

in .env file you will found main configuration:

Enter your api public folder url here

![image](https://user-images.githubusercontent.com/2854469/222907079-4fe02a69-c4f3-4a02-8494-1cfd75cd35e1.png)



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
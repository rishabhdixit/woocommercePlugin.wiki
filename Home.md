# woocommercePlugin

## 1. Architecture/Technology stacks:

The entire app would be built on Angularjs and BuildFire. Here in angularjs we will follow MVVM design pattern. BuildFire provide us multiple method by which we can fetch and update information on server. Methods included are 
* buildfire.messaging
* buildfire.datastore
* buildfire.imageLib
* buildfire.components
* buildfire.services
* buildfire.spinner

In addition of these we would explore some of the angularJs and jquery based. There are some animation need to perform on app. [Angular-Animate](https://docs.angularjs.org/api/ngAnimate) is the angularjs module that will help us on those animation. [Angular-Route](https://docs.angularjs.org/api/ngRoute/service/$route) is used to navigate to different view in app. [WooCommerce REST API](http://woothemes.github.io/woocommerce-rest-api-docs) allows WooCommerce data to be created, read, updated, and deleted using JSON format.

## 2. Standardization: 

**Lazy Loading:** We will use [ngInfiniteScroll](https://github.com/sroze/ngInfiniteScroll) for lazy loading. We will fetch 12 items on every single hit. 

**Caching:** Caching will be done by buildfire API mainly. It includes Image caching API buildfire.imageLib.

**Refreshing:** Refresh will be enabled for this plugin. 

**Styling:** UI Design will be done using [BuildFire-Style-Helper-Documentation](https://github.com/BuildFire/sdk/wiki/BuildFire-Style-Helper-Documentation). It has pre build style classes that we can use to improve UX of the plugin.

## 3. Widget: 

This is the basic Emulator where user can see the real-time changes whenever there is any change in control panel. When user modify any of the data it automatically save data on database in the control panel.


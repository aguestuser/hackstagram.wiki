# Home

**Table of contents**
* [Install](#install)
* [Config / Run/](#config)
* [Changing some stuff](#changing)
* [To Do](#todo)
* [Wish List](#wishlist)
* [Inspecting mongo database](#mongo)



<a name='install'>
## Install Meteor
* [see this guide](https://github.com/meteor/meteor/wiki/Meteor-Cordova-Phonegap-integration)
`$ curl https://install.meteor.com | /bin/sh`


<a name='config'>
## Config / Run

* [guide to meteor with cordova](https://github.com/meteor/meteor/wiki/Meteor-Cordova-Phonegap-integration)
* [guide to publishing to google play store]((https://github.com/meteor/meteor/wiki/How-to-submit-your-Android-app-to-Play-Store))
* [meteor example projects repo](https://github.com/meteor/mobile-packages/tree/master/examples/solomo)
* [cordova apis](http://docs.phonegap.com/en/edge/cordova_plugins_pluginapis.md.html#Plugin%20APIs)



* clone this repo 
* run locally with `meteor`

2. deploy with `meteor deploy hackstagram.meteor.com`
3. build with `meteor build ../hackstagram_compiled --server=hackstagram.meteor.com`
4. extract apk with `cd <where_you_have_it>` then `tar -zxvf hackstagram.tar.gz`
5. sign it [using these instructions]
   * keytool -genkey -alias hackstagram -keyalg RSA -keysize 2048 -validity 10000
   * password: wifi (but subued, you know: bangless)
4. load it to your phone [using these instructions](http://www.ubergizmo.com/how-to/how-to-install-apk-files-sideloading-on-android/)
* might require installing [Android File Transfer for Mac](https://www.android.com/filetransfer/#tips)

<a name='changing'>
## Changing some stuff
* here's a [useful to commit](https://github.com/aguestuser/hackstagram/commit/4811451950ed1846d15e5383c1e962794bc823f5) to consult about how to change stome stuff across the stack of the app

<a name='todo'>
## To Do

* ~~take a picture "in the wild!"~~
* ~~learn about re-deploying by:~~
  ~~* change text, redeploy -- does it push?~~
  ~~*~~
* ~~brainstorm cool features~~
* learn how to deploy to Play store & update
* read docs

<a name='wishlist'>
## Wish List

* photos
  * ~~captioning~~
  * ~~logins/account~~
  * ~~edit caption~~
  * vote up/down
  * view nearby
  * deploy
  * delete picture
  * styling with bootstrap(?)


* intersection sharing

* polls to nearby peeps

* where are my friends
* collapse multiple photos into cluster

* notifications

<a name='mongo'>
## Inspecting mongo database

* Projection query: 
```
db.photos.find({}, {marker: true})
```
* Updating the $set field:
```
Photos.update({_id: photoId},
              {
               $set: {'marker.infoWindowContent': "<div>" + caption + "</div>" + "<a href='/pictures/" + photoId + "'> <img width='100' src='" + imageData + "' /></a>"}
              }
);
```
# An Introduction to Firebase

![firebase-poster](https://1.bp.blogspot.com/-YIfQT6q8ZM4/Vzyq5z1B8HI/AAAAAAAAAAc/UmWSSMLKtKgtH7CACElUp12zXkrPK5UoACLcB/s1600/image00.png)

For my [final project](https://github.com/tnanhekhan/vocab) for the Web Development Minor, I built my project with the [Firebase Platform](https://firebase.google.com/). Firebase is a platform which has a bunch of infrastructure and services that are maintained and operated by Google. Think with services and infrastructure about things like analytics, authentication, databases, file storage, push notifications, machine learning and much more. Firebase is a kind of back-end but in the cloud.
## Table of Contents
- [Platforms](#platforms)
- [Setup](#setup)
- [Authentication](#authentication)
- [Cloud Functions](#cloud-functions)
- [Cloud Storage](#cloud-storage)
- [Database](#database)
- [Conclusion](#conclusion)
- [Sources](#sources)

## Platforms
Firebase can be used on many different platforms:

![platforms](https://i.imgur.com/N7q7yX9.png)

For each of these platforms there are different use cases. Think about sending push notifications on phones for example or storing data in a database. Firebase each has their own SDK per platform. Here is an overview of Firebase functionalities per platform:

![platform-functions](https://i.imgur.com/02YEgra.png)

For mobile platforms you can let Firebase handle app distribution, push notifications, in-app messages and much more for example. For a web platform you can let Firebase handle the hosting of the site. Within this article we will discuss a few functionalities of Firebase.

## Setup
All Firebase projects first need to be setup up through the [Firebase Console](https://console.firebase.google.com). Firebase has a Free plan you can use which has a few caps in place for stuff like simultaneous database connections or storage limits. You can find the pricing and the caps here: https://firebase.google.com/pricing.

Initializing Firebase projects has to be done through the firebase console or through the [Firebase CLI](https://firebase.google.com/docs/cli). For the more visual developer you can use the web console. Your console will probably look a bit like this with less projects:

![firebase-console](https://i.imgur.com/4ryhiv6.png)

You can set up a demo project so you can look at what you can expect. You can create a new project where there is a walkthrough you can follow. When you've created your project you can see the console of your Firebase project:

![firebase-project-console](https://i.imgur.com/FeR5OFp.png)

Welcome to Firebase.

## Authentication
You can have Firebase handle the authentication for your app, so you don't have to worry about storing and encrypting passwords. You have a lot of providers you can enable, like login through Google, Facebook, Microsoft and much more:

![login-providers](https://i.imgur.com/N4ZA0z4.png)

All these users are stored in a user table where you can manually revoke users. So the authentication also doubles as a kind of admin panel for your application. Firebase also supports a noreply service for when users verify their e-mail or try to reset their password:

![register-templates](https://i.imgur.com/fC6spUZ.png)

You can also handle two factor authentication through Firebase:
![2fa](https://i.imgur.com/jw3kxXN.png)


## Cloud Functions
With Firebase Cloud Functions you can run Node.js code in response to events triggered in your application. So it is a kind of "serverless" Node back-end. For my final project I run an Express app and a DialogFlow app completely through Cloud Functions only, there is no Heroku dyno or something else running. [Here is some documentation](https://firebase.google.com/docs/functions/http-events) by Firebase so you can get started yourself for running Express Apps through Cloud Functions. Here is a snippet from the documentation:
```javascript
const express = require('express');
const cors = require('cors');

const app = express();

// Automatically allow cross-origin requests
app.use(cors({ origin: true }));

// Add middleware to authenticate requests
app.use(myMiddleware);

// build multiple CRUD interfaces:
app.get('/:id', (req, res) => res.send(Widgets.getById(req.params.id)));
app.post('/', (req, res) => res.send(Widgets.create()));
app.put('/:id', (req, res) => res.send(Widgets.update(req.params.id, req.body)));
app.delete('/:id', (req, res) => res.send(Widgets.delete(req.params.id)));
app.get('/', (req, res) => res.send(Widgets.list()));

// Expose Express API as a single Cloud Function:
exports.widgets = functions.https.onRequest(app);
```

It looks basically the same as a standard express app, only at the end you use `functions.https.onRequest(app);` instead of running your own http server. Because cloud functions itself acts as the server. When developing on a local machine you also use `firebase serve` instead of your own node / nodemon command. With [Firebase Hosting](https://firebase.google.com/docs/hosting) you can lead your application to your express app instance running in Cloud Functions.

## Cloud Storage
With Firebase Cloud Storage you can upload and download files from clients. You can implement a image upload system for example like I did for my final project. Firebase Cloud Storage works like having your own Google Drive instance for your application. Within this instance you can upload any file structured with folders. Here is a screenshot how it looks:

![cloud-storage](https://miro.medium.com/max/2000/0*b0FqITXZJvls0BAH)

In the example about you see a table with a bunch of jpeg images. `gs://a-cloud-storage-blog.appspot.com` is the Firebase Cloud Storage Bucket Instance where all these images are stored. You can access these images through a generated url that is delivered by the Google Firebase CDN.


## Database
Firebase has two Database types: The [Cloud Firestore](https://firebase.google.com/docs/database?authuser=0) and the [Realtime Database](https://firebase.google.com/docs/database?authuser=0). Cloud Firestore is proper database that is highly scalable with fast queries and the Realtime Database is mostly used for smaller apps where efficiency and low latency is more important. Firebase has a [survey](https://firebase.google.com/docs/database/rtdb-vs-firestore?authuser=0) that helps you decide which database to use.

The Realtime database and Cloud Firestore both have structures that are very similar to JSON. The difference between the realtime database and cloud firestore is that the realtime database basically works as one large JSON file. The Cloud Firestore however is split up in smaller json files called documents. Another document-oriented database you might be familiar with is [MongoDB](https://www.mongodb.com/). Here is a screenshot of the structure of Cloud Firestore:

![cloud-firestore](https://camo.githubusercontent.com/5b7ef2353e46bcb83366ad3444c57aae5091fd58/68747470733a2f2f692e696d6775722e636f6d2f453033553432362e706e67)

## Conclusion
Firebase is an incredible platform that helps setting up your applications architecture. You don't have to worry about maintaing and deploying any servers because all of it is handled by Firebase. I recommend reading through the [Firebase Documentation](https://firebase.google.com/docs   
) if you want to know more about Firebase and how to use it. You should also make a test Firebase project for yourself and mess around with all it has to offer!

## Sources
https://firebase.google.com/docs   
https://medium.com/firebase-developers/what-is-firebase-the-complete-story-abridged-bcc730c5f2c0   
https://medium.com/google-developers/firebase-google-cloud-whats-different-with-cloud-storage-a33fad7c2b80  




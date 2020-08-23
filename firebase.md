# Firebase

## Table of contents

- [Introduction](#intro)
- [Database: Firestore](#firestore)
- [Automated functions & sending transactional e-mails: Cloud Functions](#cloud_functions)
- [Credentials](#credentials)

<a name="intro"></a>
## Introduction

Could we have our own registration platform? Fully customizable and without having to go through a third party service?

The answer is yes! It requires a cloud service, though. No problem, there are plenty. Some even have free plans, like Firebase, the service we have chosen.

[Firebase](https://firebase.google.com) is a Google service that provides for free the capacity to store data online and do automated operations on the data collected.

There exists two database service. The legacy Realtime Database, and the more recent Firestore service. Firestore is programmed to supersede Realtime so we will only be using and talking about Firestore.

The idea here, is that we can have a static website with some javascript and the javascript send informaiton to the Firebase server. Firebase can filter requests to check for the sender's credentials through a set of rules. Then the server store or send data depending on the query.

It is thus possible to set up an automated e-mail service using Firebase. The Firestore database gets modified (modified or new registration), an event is sent to the Firesbas Cloud Function service and activate a function that send an e-mail using an e-mail account.

Link to Firebase: [https://firebase.google.com](https://firebase.google.com)

<a name="firestore"></a>
## Firestore

Firestore is our database. We store all the participants data on it. We also use it to catalog the labs within Paris-Saclay.

The rest of the presentation on Firestore is done in another file:

[Firestore](firestore)

<a name="cloud_functions"></a>
## Cloud Functions

Cloud Functions are used to send transactional e-mails whenever a participant is added to the Firestore database or when a participate updates its data. It provided to participants a feedback so that they know their data have been saved.

The rest of the presentation on Cloud Functions is done in another file:

[Cloud Function](cloud_functions)

<a name="credentials"></a>
## Credentials

They can be found on our Google Drive and then on Firebase. First check in our Google Drive the `Website > Firebase` folder.

They are two important credentials:

- for Firebase (admin rights used for Cloud Functions)
- for sending email (the gmail login ID and password)
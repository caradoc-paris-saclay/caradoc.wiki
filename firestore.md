# Firestore

## Database Structure

Essentially there are two object in Firestore:

- Collections: set of documents
- Documents (containing the data through a dictionary with key:value pairs)

We created some collections for our needs:

- email
- participants
- laboratories

The `email` and `participants` collections are used together for collecting participants registration data.

The `laboratories` collection is used to reference all the labs in University of Paris-Saclay. In order to suggest them during registration and to collect all the emails of all the labs to reach post-docs.

### Registration

The idea was to be able to create a new document in the `participants` collection everytime someone would send a form using an e-mail address not already on the database.

Then we wanted to protect the privacy of the participants by preventing anyone from just pulling the data of all the participants from the databse without having the right authorisation.

Lastly, we wanted each participant to be able to update their date without generating a new document in the `participants` collection.

How to do all that?

A two fold answer:

- using Firestore rules
- using document ID

### Rules

Our Firestore rules look something like that:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if false;
    }
    function prefix(){
      return /databases/$(database)/documents;
    }
    match /participants/{participantID}{
      allow write;
      allow read: if exists(/$(prefix())/participants/$(participantID));
    }
    match /email/{emailID}{
      allow write;
      allow read: if exists(/$(prefix())/email/$(emailID));
    }
  }
}
```

#### Paths

The way it works, is that each document in the database has a unique path. Rules are applied to a certain path.

For instance, if we have a docmuent called "bar" in a collection "bar" at the root of our Firebase Project called "myProject", its path would be:

```
/databases/myProject/documents/foo/bar
```

The paths are concatanated in the rules files progressively. For instance, when you see:

```
 match /databases/{database}/documents {
    match /participants/{participantID}{
         }
    match /email/{emailID}{
    }
  }
}

```

It means that we are looking the collections `particpants` and `email` that exist in the database. The paths are then:

```
/databases/myProject/documents/participants/{participantID}
/databases/myProject/documents/email/{emailID}

```

#### What is the symbole `{something}` ?


Think of the string `{something}` within paths as a variable and placeholder. This variable is then substituted by all the `databse`, `collections` or `documents` found on the database at the location of the path where we placed the `{something}` placeholder.

For instance in `/databases/{database}/documents`, `{database}` represent all the elements directly in the `/databases/` folder, and, in `/participants/{participantID}`, `{participantID}` represents all the documents found in the collection `participants`.

There exists a special wildcard `{document=**}` that it used to select all the possible paths from a certain location in the arboresence.


The `{document=**}` instruction means that the specified rules are applied to all the documents found within any dabase. Given where it is placed, it means all the possible path, but only under ` /databases/{database}/documents`. 

#### What are the rules?

You can specify rules for accessing the reading or writing the data.

The `read` keyword actually replace two disctinct keywords: `get` and `list`.

Same for `write` which replaces `create`,`update` and `delete`.

It means that a condition used on `write` will be applied when `create`, `update` and `delete` operations are used.

The basic concepts of rules is that you can make rules using conditions applied on paths but you can't access the document data to make a rule. The path basename of a colelction it its name, and the basename of a document is its ID. We can chose the name/ID at the moment of the creation of the colleciton/document. Then it can't be modified and must stay unique.

Some functions are proposed to us to asses paths. One of them is `exists` wich check if path exists.

#### Application of `exists` 

We use the `exists` function in the same way for reading elements from `email` and `participants`.  That is that we check if the ID of the document that we query exists in our collection.

We use this in two different ways here.

##### Adding participant / protecting their data

First of all, we use the document ID in the collection `participants` as registration ID. To access the information of a participant, you must provide the correct ID. If the ID doesn't exits, then the database will return nothing. Also, it is impossible to ask for a list of all participants, because the operation `list` doesn't provide any ID. This way, the information is safe.

We send the registration `ID` to the e-mail address provided through the registration form. The user receives an e-mail with a link that puts the ID in the URL bar. Then the website javascripts collect this ID and make a query to Firestore to retreveive the participant's iformation to allo the participan to update its information.

Ok, so we found a way to add participants and to allow them to update their data while protecting their privacy. Now we have to make sure that if participants submit twice the same email address, they won't be creating a new document.

This is when the `email` collection comes in.

##### Unicity of participant on the databe

Here we consider that a participant is an e-mail address (we don't care about name, phone number, etc.).

Since we can't access the list of all participants on our databse from our javascript (to prevent a milicicous programmer to steal all our private data), and that we can't ask the database, using rules, to compare our query with the content of documents from the collection `participants`, we then need to make for each email address a document whose ID would be the email address, in order to expose it.

When a new participant is added, we take the e-mail address and we create a new document in `email` whose ID is the e-mail address and that contains the ID of the document in `participants` corresponding to this address. 

This way, users provide an email, we used it to fetch a document from the `email` collection if it exist. If doesn't exist, we create a pair fo dcouments (participant, email), if it exist, the corresponding document in `participants` is updated with the information provided in the form.

Therefore, we can't have two documents in `participants` for the same e-mail address. Moreover, to access the private data of a participant, you must have either the `ID` of the document in the colleciton `participants`, or already know the participant `email` address (which was essentially what we were hiding).


### Laboratories

This collection is open to all, since the data are public.

### References:

[https://medium.com/@aaron_lu1/firebase-cloud-firestore-add-set-update-delete-get-data-6da566513b1b](https://medium.com/@aaron_lu1/firebase-cloud-firestore-add-set-update-delete-get-data-6da566513b1b)
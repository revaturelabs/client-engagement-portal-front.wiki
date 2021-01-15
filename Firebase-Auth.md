![Logo](https://cdn.discordapp.com/attachments/760248108495274024/778004613910888458/RevatureWithText.png)
## Table of contents
* What is Firebase?
* What is Firebase Authentication?
* Utilizing Firebase.
* Instructions for Next Sprint.

## What is Firebase?
Firebase is Google's mobile and web development platform and is a software as a service. Firebase offers a variety of tools including authentication, storage, hosting, cloud functions, messaging, security, analytics, and much more. In order to use Firebase you simply have to create a Firebase project and connect your web or mobile application to the project. For this project, we are using the Web capabilities of Firebase, meaning we implemented a Firebase project via JavaScript. Firebase is compatible with both Android and iOS.

## What is Firebase Authentication?

Firebase Authentication provides backend services, easy-to-use SDKs, and ready-made UI libraries to authenticate users to an application. It supports authentication using passwords, phone numbers, and popular federated identity providers like Google, Facebook and Twitter.

Firebase Authentication integrates tightly with other Firebase services, and it leverages industry standards like OAuth 2.0 and OpenID Connect, so it can be easily integrated with a custom backend. Creating new users is as easy as a single method call on the firebase object. Same with signIn, signOut, and other authentication checks/calls.

## Utilizing Firebase Authentication.

We are utilizing Firebase Authentication both on the client and the server. In order to utilize Firebase client-side we added the npm dependency 'firebase' to our React application. From there, we created a Firebase configuration object and instantiated our Firebase app by calling the `.initializeApp()` method and passing it our Firebase configuration object. From there, we implemented a Firebase Provider Wrapper component that held our firebase instance, the configuration, and a secondary Firebase App that would be used supplementary to create a client-user as an admin without resetting the current firebase user. Within that component we are handling any firebase authentication state changes and resetting the application state accordingly.

Firebase Authentication also creates a JWT token that must be included in the header of a request being sent to a authenticated endpoint on the server. The Firebase configuration object utilized on the client-side is completely secure and should be included. 

In order to utilize Firebase Authentication in a custom server we had to include the Firebase admin-SDK within our Spring Boot program. The firebase admin client config file SHOULD NOT be added to version control and should remain in environment variables on the server. When a request comes in with the appropriate JWT header holding our Firebase tokenId of the requesting user, our Auth Aspect will check the validity of that token through the following method:

`FirebaseToken auth = FirebaseAuth.getInstance().verifyIdToken(req.getHeader("tokenId"))`

If the token is validated, the aspect proceeds to the secure endpoint. 

From the previous sprint, roles of admin or client were being stored in Cognito for frontend authentication of UI/UX pages. In order to implement this with Firebase we utilized custom claims creation on the backend via the Firebase admin-SDK and were able to receive those roles on the front end on sign-in as well. 

*Backend claims:*
```
	Map<String, Object> claims = new HashMap<String, Object>();
	claims.put("role", "admin");
	UserRecord userRecord = FirebaseAuth.getInstance().getUserByEmail(email);
	FirebaseAuth.getInstance().setCustomUserClaims(userRecord.getUid(), claims);
```
*Frontend claims:*

After receiving a firebaseUser from 
```
firebase.auth().onAuthStateChanged((firebaseUser)=> { ... })
```

```
firebaseUser?.getIdTokenResult(true).then((idTokenResult)=> {
        if (idTokenResult.claims.role) {
            ...
        }
   ...
});
```

## Instructions for the Next Sprint.

Mocking the firebase configuration and application made it difficult to do unit testing but perhaps with more time in the next sprint more verbose tests for the firebase container component could be implemented to further strengthen the support of future Firebase development within the client-engagement portal.

Firebase has a Cloud Messaging service that lets you reliably send message at no cost. We don't know if this would be a replacement to a service like AWS messaging queues but it may be of value to research the further uses of firebase for this application. 


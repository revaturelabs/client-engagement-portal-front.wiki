![Logo](https://cdn.discordapp.com/attachments/760248108495274024/778004613910888458/RevatureWithText.png)
## Table of contents
* What is Cognito?
* What is Amplify.
* Utilizing Amplify/Cognito.
* Instructions for Next Sprint.

## What is Cognito?
Amazon Cognito is a simple user identity and data synchronization service that helps you securely manage and synchronize app data for your users across their mobile devices. You can create unique identities for your users through a number of public login providers (Amazon, Facebook, and Google) and also support unauthenticated guests. You can save app data locally on users’ devices allowing your applications to work even when the devices are offline. With Amazon Cognito, you can save any kind of user data in the AWS Cloud, such as app preferences or game state, without writing any backend code or managing any infrastructure. We access Amazon Cognito via Amazon Amplify.

## What is Amplify?
AWS Amplify is a set of products and tools that enables mobile and front-end web developers to build and deploy secure, scalable full-stack applications, powered by AWS. With Amplify, you can configure app backends in minutes, connect them to your app in just a few lines of code, and deploy static web apps in three steps.

The Amplify Framework consists of 3 components including libraries, UI components, and a CLI toolchain. Components can be used together or on their own. Organized by use case, Amplify Libraries and UI components are powered by AWS services. They are open source and work with your existing front-end frameworks (React, React Native, Angular, Vue, Ionic) and iOS/Android IDEs. The Amplify Command Line Interface (CLI) is a toolchain to create and maintain serverless backends on AWS. Configure cloud functionality by following a simple, interactive workflow for specifying app capabilities, including the data model and auth requirements

## Utilizing Amplify / Cognito.
Whenever you want to interact with Cognito you will need to import {Auth} from 'aws-amplify'. For this application, the main functions we use to interact with Cognito are:
* auth.signIn() returns a Cognito user-session object, which contains the access token and session variables, among many, many other things.
* auth.signOut() signs the current user out. Shocker.
* Auth.signup() is used for adding a user into the user pool.
* auth.currentUserInfo() is a promise that returns all of the information of the current user.
* Auth.currentSession().getAccessToken().getJwtToken() returns the JWT token for being passed into the header of all axios functions. 

***

While the user is signed in, the front-end sends the back-end a jwt token in the header of every request. Within the front-end, you can access any session variable of the user via the returned Cognito user-session object. 

Check out [This Link](https://docs.amplify.aws/cli/start/install#install-the-amplify-cli) for more info.

## Instructions for the Next Sprint.
* Step one: download the project from the repo. 
* Step two: delete the amplify folder in the front end.
* Step three: run "npm install -g @aws-amplify/cli".
* Step four: run "amplify configure". It will prompt log in to AWS and prompt you to configure an IAM user within the desired region.
* Step five: Check out [This Link](https://docs.amplify.aws/cli/start/install#install-the-amplify-cli) for more info.

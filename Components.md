
![Logo](https://cdn.discordapp.com/attachments/760248108495274024/778004613910888458/RevatureWithText.png)
## App.tsx
The Main Component that contains the router defining the URL Paths and their corresponding components or views to be rendered per path.
* "/" redirects to "/login".
* "/login" rendered the LoginPage view.
* "/home" renders the HomePage view. (The Client Homepage Specifically)
* "/admin" renders the AdminPage view.
* "/batch/:batchID" renders the Batch Information view
* "/loading" renders the loading view [should be refactored as just a component for next sprint]
# Views

## Admin Page
Contains:
* NavBar
* Batch Forms
* New Client Button
## Batch Information Page
Contains:
* NavBar
* BatchInformation
## Home Page (Client)
Displays Spinner While Loading Batch Cards
Contains:
* NavBar
* Batch Cards
## Loading Page
intermediary page to determine what type of account the user is and redirects them appropriately
## Messages Page
Contains:
* MessageModal
* Messages
  * ReplyModal
## Login Component
Contains:
* Login Component

# Components

## PrivateRoutes

Functionalities:
These private route components check the current redux state of the user for their existence and role. If the user is authenticated they are provided access to the private components, if not then they are redirected to the login page or their respective admin/client home.

Contains:
* PrivateAdminRoute
* PrivateClientRoute
* PrivateRoute

For Future Sprints:
The first if statement should be based on a different value [see Firebase wiki for more information](https://github.com/revaturelabs/client-engagement-portal-front/wiki/Firebase-Auth) 

Side-Effects:
Currently leaves an unauthorized user indefinitely on the loading page if they tried to access /admin or /home.

## FirebaseContainer:

Contains:
* Firebase Config object
* useEffect() for page refreshes and persisting a user's session.
* A secondary Firebase App for adding new clients via an admin's portal.

Functionality:
Wraps the application to provide the current firebase application state and configuration. Allows us to access the current session of the user within any child components.

## NavBar Component
The NavBar Component includes a logo, welcome text, and a drop-down menu. The Navbar and menu currently possess the following functionalities:
* Welcomes the User by name if they are an admin or by company name if a client.
* Open Menu
* Select Logout and other Drop-down items passed via props.

## Associate Card 
Gives some brief information about an associate For the batch information page. (First Name, Last name, tech scores, test scores. Contains the following functionality
Functionalities:
* Display Associate Card Model (gives more info about the associate)
* calculates average test score of associate

## Associate Card Factory
Builds Associate Cards and places them in the carousel (in Batch Information)

## Associate Card Model ...

## Batch Average Graph
Generates a bar graph showing the average assessment score by associate.

## Performance Standings Graph
Generates a doughnut graph displaying the current performance of the batch based on each associate's overall grade average.

## Batch Card
Displays a summary of a particular batch in a compact card format for the client after the batch has been mapped to that client.
* creates a button that will redirect to the batch information page and passes along props required to populate that page.

## Batch Forms
Renders the Map batch to client and Unmap batch to client desktop and mobile forms on the Admin Page.

## Batch Information
Main component for Batch Information Page. Displays the detailed batch information of a batch card.

##  Login Component
Renders the Login form on the login page for clients or admins to login.

## Messages
Fetches and renders messages from the database by the logged in users email. Shows both messages sent and received by user. All admins see the same messages by clients, even if a specific admin_id is attached to the message. When a client requests more batches or innervations, a new message will be created based on the request message.

## MessageModal
Renders a ReactStrap Modal with a ReactStrap Form where a user can send a new message to the other party.
* Admin - Sends message to specified Client
  * Title - HTML <input/> type: text, for titling your message.
  * Client - ReactStrap type: selected, for choosing a client to send a message to.
  * Message - ReactStrap type: textArea, for writing your message.
* Client - Sends one message to "all" admins (no admin-id specified, but all admins will see message)
  * Title - HTML <input/> type: text, for titling your message.
  * Message - ReactStrap type: textArea, for writing your message.

## ReplyModal
Renders a ReactStrap Modal with a ReactStrap Form where a user can reply to a given message. The same view is given for clients and admins.

## New Client Button
Renders a button on admin page that you can click to open up a modal to create a new user (Client Or Admin)
*Dynamically renders form based on whether client or admin is selected.

## Plan Intervention Modal
Renders a button on batch information page that opens modal for client to request intervention with a batch.
When the client sends a request, all administrators will receive an email notification containing the client request message. Then, a new message will be sent to admins based on the request message.

## Request Batch Card
Default content to display when the signed in client has no batches.

## Request Batch Card Modal
Renders a button on batch card page that opens modal for client to request more batches.
When the client sends a request, all administrators will receive an email notification containing the client request message. Then, a new message will be sent to admins based on the request message.
...




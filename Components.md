
![Logo](https://cdn.discordapp.com/attachments/760248108495274024/778004613910888458/RevatureWithText.png)
## Main Component
The Main Component contains the router defining the URL Paths and their corresponding components or views to be rendered per path.
* "/" redirects to "/login".
* "/login" rendered the LoginPage view.
* "/home" renders the HomePage view. (The Client Homepage Specifically)
* "/admin" renders the AdminPage view.

## NavBar Component
The NavBar Component includes a logo, welcome text, and a drop-down menu. The Navbar and menu currently possess the following functionalities:
* Welcomes the User by name.
* Open Menu
* Select Logout and other Drop-down items passed via props.

## Associate Card 
Gives some brief information about an associate For the batch information page. (First Name, Last name, tech scores, test scores. Contains the following functionality
Functionalities:
* Display Associate Card Model (gives more info about the associate)
* calculates average test score of associate
*

## Associate Card Factory
Builds Associate Cards and places them in the carousel (in Batch Information)

## Associate Card Model ...

## Batch Card
Displays a summary of a particular batch in a compact card format for the client after the batch has been mapped to that client.
* creates a button that will redirect to the batch information page and passes along props required to populate that page.

## Batch Forms
Renders the Map batch to client and Unmap batch to client desktop and mobile forms on the Admin Page.

## Batch Information
Main component for Batch Information Page. Displays the detailed batch information of a batch card.

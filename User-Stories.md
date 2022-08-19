# Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


<br></br>
# Servers

### Create Server

* As a logged in user, I want to be able to create a new server.
  * When I'm on the `/new-server` page:
    * I can create a new server and provide a name.
      * So that I can communicate with my friends.

### Viewing Server

* As a logged in user, I want to be able to view all servers that I have joined.
  * When I'm on the `/servers` page:
    * I can view all of the servers that I belong to.
      * So that I can interact with people that are in the same server.

* As a logged in user, I want to be able to view a specific server and its associated channels.
  * When I'm on the `/servers/:id` page:
    * I can view the content of the server, as well as the associated channels and messages.
      * So that I can interact with people that are in the same server.

### Updating Servers

* As the owner of the server, I want to be able to edit the name of my server by clicking an Edit button associated with the server anywhere that server appears.
  * When I'm on the `/servers` or `/servers/:id` pages:
    * I can click "Edit" to change my server's name.
      
### Deleting Servers

* As a logged in user, I want to be able to delete my server by clicking a Delete button associated with the server.
  * When I'm on the `/servers` or `/server/:id` pages:
    * I can click "Delete" to permanently delete a server and all of its associated channels and messages.
      

<br></br>
# Channels

### Create channels

* As a logged in user, I want to be able to create a new channel.
  * When I'm on the `/servers/:id/channels` page:
    * I can create a new channel and provide a name.
      * So that I can communicate with my friends.

### Viewing channels

* As a logged in user, I want to be able to view all channels.
  * When I'm on the `/servers/:id/channels` page:
    * I can view all of the channels.
      * So that I can interact with people that are in the same server.

* As a logged in user, I want to be able to view the channels.
  * When I'm on the `/servers/:id/channels` page:
    * I can view the messages inside the channels.
      * So that I can interact with people that are in the same channels.

### Updating Channels

* As the owner of the server, I want to be able to edit the name of my channel by clicking an Edit button associated with the channel anywhere that server appears.
  * When I'm on the `/servers/:id/channels` pages:
    * I can click "Edit" to change my server's name.
      
### Deleting Channels

* As the owner of the server, I want to be able to delete channels by clicking a Delete button associated with the channel.
  * When I'm on the `/servers/:id/channels` pages:
    * I can click "Delete" to permanently delete a channel and all of its associated messages.
      

<br></br>
# Live Chat 

### Start a live chat

* As a logged in user, I want to live chat with other users.
  * When I'm on the `/servers/:id/channels/:id` page:
    * I can send messages.
      * So that I can communicate with my friends.

### Viewing chat messages

* As a logged in user, I want to be able to view all messages in the particular channel.
  * When I'm on the `/servers/:id/channels/:id` page:
    * I can view all of the messages in that particular channel.
      * So that I can see what others are saying.
      
### Deleting messages

* As a logged in user, I want to be able to delete messages by clicking a Delete button associated with the chat.
  * When I'm on the `/servers/:id/channels/:id` page:
    * I can click "Delete" to permanently delete a message.

<br></br>
# Direct Messaging 

### Send a direct message

* As a logged in user, I want to send a private direct message to other users.
  * When I'm on the `/servers/private/:id` page:
      * I want to be able to be able to search for a username and send them a direct message

### Viewing direct messages

* As a logged in user, I want to be able to view all my direct messages in one location.
  * When I'm on the `/servers/private/:id` page:
    * I can view all of the messages between me and the invited user.
      * So that I can continue conversation. 
      
### Deleting direct messages

* As a logged in user, I want to be able to delete direct messages that I have sent by clicking a Delete button associated with the direct message.
  * When I'm on the `/servers/private/:id` page:
    * I can click "Delete" to permanently delete a direct message.


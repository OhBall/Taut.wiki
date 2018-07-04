* Root
  * App
    * Top NavBar
    * Main Page
    * Left Sidebar

## NavBar
  * Components: 
    * Navigation Elements (search, activity, starred items)
    * Information elements
      * State: selected chat / channel

## Main Page
  * Left Sidebar
    * Workspace Information
      * State: workspace[:id]
    * Channels Container
      * State: workspace[:id]
      * Channels List
        * State: Channel[:id]
        * Channel List-Element
          * State: Channel[:id, :name]
    * Direct Messages Container
      * Direct Messages List
        * State: users opened dm's
        * Direct Messages List-Element
          * DMConvo[recipient]
    * State: selected chat/channel
  * Live Chat
    * State: selected chat/channel [:id]
    * Messages Container
      * Messages for Date List
        * Message List-Item
    * Message Form 
      * * State: selected chat/channel [:id], current_user[:id]
  
![Main Page Wireframe](https://imgur.com/BZ8qsi4.png)

## Create Channel Form
  * Escape Button (returns to Main Page)
  * Create Channel Form
![Create Channel Wireframe](https://imgur.com/aUz1XC3.png)

## Start Direct Messages Form
  Same view as Create Channel Form, but with different form contents
  * Create DM Form
    * Search Bar
    * Suggestions List
      * Suggestions List-Items
![Start DMs wireframe](https://imgur.com/LpYRvjJ.png)
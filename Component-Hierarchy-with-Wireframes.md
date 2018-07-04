* Root
  * App
    * Top NavBar
    * Main Page
    * Left Sidebar

## NavBar
  * Components: 
    * Navigation Elements (search, activity, starred items)
    * Information elements
      * State: selected chat / channel [:id]

## Main Page
  * Left Sidebar
    * Workspace Information
      * State: workspace[:id]
    * Channels Container
      * State: workspace[:id]
      * Channels List
        * State: Channel[:id]
        * Channel List-Element
          * State: Channel[:id]
    * Direct Messages Container
      * Direct Messages List
        * State: users opened dm's
        * Direct Messages List-Element
          * DMConvo[:id]
    * State: selected chat/channel
  * Live Chat
    * State: selected chat/channel [:id] (Passed down to all children)
    * Messages Container
      * Messages for Date List
        * Message List-Item
          * State: message[:id] 
    * Message Form 
      * State: current_user[:id]
  
![Main Page Wireframe](https://imgur.com/BZ8qsi4.png)

## Create Channel Form
  * State: Workspace[:id]
  * Escape Button (returns to Main Page)
  * Create Channel Form
![Create Channel Wireframe](https://imgur.com/aUz1XC3.png)

## Start Direct Messages Form
  Same view as Create Channel Form, but with different form contents
  * Create DM Form
    * Search Bar
    * Suggestions List
      * State: Workspace.users
      * Suggestions List-Items
        * user[:id] 
![Start DMs wireframe](https://imgur.com/LpYRvjJ.png)
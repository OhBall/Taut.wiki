* Root
  * App
    * Top NavBar
    * Main Page
    * Left Sidebar

## NavBar
  * Components: 
    * Navigation Elements (search, activity, starred items)
    * Information elements
      * State: 
        * ui[selectedConvo][convoType]
        * ui[selectedConvo][convoId]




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
    * State: 
        * ui[selectedConvo][convoType]
        * ui[selectedConvo][convoId]
  * Live Chat
    * State (Passed down to all children): 
        * ui[selectedConvo][convoType]
        * ui[selectedConvo][convoId]
    * Messages Container
      * Messages for Date List
        * Message List-Item
          * State: message[:id] 
    * Message Form 
      * State: current_user[:id]
  
![Main Page Wireframe](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/C6a400b4a362749a89dc279efa959271a/projects/Mb3f8ddf3a1d76b15abcd3dc8474ba8791530666248824/pages/3b3d55e1a7384b0fa6ad1747f0086676/image/3b3d55e1a7384b0fa6ad1747f0086676.png)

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
## 1/26
* Model
    * Database of books/users
    * Constructed by backend (not sure which language yet)
    * Holds all info
* View(UI)
    * Constructed using HTML/CSS
    * Display textbooks on sale, Craigslist style organization
    * Projecting what is given by Controller
* Controller (UX)
    * Any change to view happens in controller
    * Get data from Model, make stuff, give to View
    * Everything must pass through Controller
* **GOAL:** Keep Model, View and Controller files distinct from one another
    * Go over CSS/Javascript before lab on Tuesday
    * Model will be largely handled by backend
    * View and Controller almost entirely frontend
* Lots of communication necessary with backend to keep View/Controller in line with Model
    * Compromise, meet halfway, flexbility is key

## 1/30 - Lab
Redux = Library to use on top of React
* Will act as Controller
* Changes will be reflected in state and then reflected back in app
* Complicated so we'll gov over it more later

Consider doing testing, dependent on scope of project
* If time allows, should be doable
* Could use Jasmine framework
* Documentation team writing testing?
Back-end requests logging, would be helpful

Running through the app
* User prompted to login by start page
* User tries to login
    * Whitman email = controller presents view for app
    * Non-Whitman email = controller presents failure page
* List of books in app
    * Each book has drop own showing all sellers of book/all copies on sale
        * Drop down or dedicated page? Disagreement for now

**GOAL:** Post potential designs in Slack page

## 2/2
* Develop website first then port to mobile app
* Start with list view on site
    * Add grids afterwards?
* System like Amazon or Ebay?
    * Amazon = Click on book, pulls up list of sellers
    * Ebay = All entries that match search listed separately
* Clicking on an entry should take you to a different page
* Want to be able to search for a book and see cheapest option
    * Sort by option in sidebar

## 2/5
* Listings showing title of book and price range
    * Selecting listing creates dropdown
    * Dropdown contains list of sellers ranked price/book condition
    * Disagreement on dropdown or new page
        * What are the advantages of dropdown vs. new page? Vice versa?
* Book condition, select from list of preset conditions
    * Can add additional description of condition, click on "More" to see
* Can upload any book, not only Whitman books
    * Add ISBN number when uploading new book?
* **Seller's persepctive:** Adding books to sell
    * Adding by title
    * Adding by ISBN
        * Necessary to be accurate on editions of textbooks
        * Could prompt user to ask to check ISBN
        * Original upload of book could force adding ISBN
            * SUbsequent adds would ask to check if ISBN is same
    * Ideally, would be able to add by either
    * Pulling info from Amazon?
    * How do people know hoe much to sell for?
        * Free market will decide
    * Option of adding picture(s) of book, not required to upload

## 2/6 - Lab
* Start writing code today?
    * Start with basics of web development
        * Code Academy links in front-end webpage
    * Get proper software installed on every ront-end member's laptop
* Time spent working with Code Academy to familiarize with languages
* FlyChecker to maintain style guidelines
    * Automatically corrects coding style based on presets
    * Could be helpful in maintaining consistent coding style
* React Tutorial
    * Public folder contains index.html file
        * Template for app
    * Use ReadMe to understand create-react-app
    * Package.json
        * Describes basic configuration of app (Name, version etc.)
    * Changes to React environment create immediate changes to webpage
    * Importing functions similarly to Python
    * Define components as class containing attributes and methods
        * Almost every component will have render() method
    * Sizing and Formatting
        * Use px for elements you want to keep the same size and % for elements you want to scale with size of the page
        * % is based on space given, not on true size of page
    * Inspecting a webpage: Ctrl + Shift + I (learn this shortcut)
    * Making a component for Login page
        * Renders login button on screen
        * Inserted into render() method of app
        * Login function sends alert for logging in when clicked (temporary)

## 2/9
* Black Pearl or USS Enterprise?
    * Enterprise: No drinking, sterile environment, but SPACE
    * Black Pearl: Lots of drinking, swashbuckling (great), grog (GREAT), scurvy...
* Nikhil cut me from the team
* Prioritize finishing React tutorial
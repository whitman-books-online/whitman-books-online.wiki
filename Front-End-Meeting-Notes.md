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


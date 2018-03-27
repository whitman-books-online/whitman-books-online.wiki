## Objective

## Team

### Updated Organizational Chart

### Individual Roles and Responsibilities

## Front-End

### User Stories

#### Seller

#### Buyer

### User Interfaces

#### The Login Screen

#### The User Profile

#### Search

##### Initiating a Search

##### Display of Search Results

#### Listings

### Components

Our application will be designed using declarative, compo sable pieces called Components. Putting these components together will form the view for our application. These components will interact with our controller, allowing the user to have meaningful interactions with our Back-End, which will form the model.

#### Component List

* \<App /\>
* \<Login /\>
* \<Home /\>
* \<Profile /\>
* \<Market /\>
* \<SellBook /\>
* \<Search /\>
* \<BookFeed /\>
* \<BookItem /\>
* \<BookPage /\>
* \<ListingFeed /\>
* \<ListingItem /\>
* \<BuyBook /\>
* \<ListingPage /\>
* \<SellerPage /\>

#### Component Structure and Primary Methods

![](https://github.com/whitman-books-online/whitman-books-online/blob/master/docs/Front-End%20Design.png)

## Back-End

### Infrastructure

### Databases

#### Frameworks
* Flask - 
* Flask SQLAlchemy - SQLAlchemy is an SQL toolkit for the Python language.

#### Information in the Database
* Users - All of the users of Whitman Books Online.
* Books - All of the current book listings on Whitman Books Online.

#### Method of Collection
* Users - Ideally retrieve user information using their Whitman ID, each user should have a unique ID.
* Books - User inputted information, collected while creating a listing.

### Search Algorithms and Implementation
Ideally the application will suggest the book titles as the user is inputting them. When the user is typing in the name of the book, it should recommend based on popularity as long as there is a book with an exact matching name starting with what the user has currently typed. As soon as no books are found, fuzzy matching is used to select the book with the highest probable match.  
#### Fuzzy Search for Lookups
* Damerau-Levenshtein Distance (DLD) - This algorithm quantifies how closely two words are related. By running this on the input and through our database we can find the most probable entry the user meant to type. We will be using an optimized version of the algorithm which seeks to align similar characters rather than test all possibilities. 
* Metaphone - This is a sql native library which is used to quickly find common misspellings of words. This can be used in tandem with other spell-checking methods.
#### Extending in C
Subprocess is likely the easiest way to spawn C processes from python. Depending on how DLD works in the SQL scripts it may not be necessary, or less efficient though. 

### Classes

#### Diagram

### API

#### List of API Functions

## Documentation

### Diagrams

### Documentation Plan

#### Sphinx

#### Source Code Documentation

##### Python

##### JavaScript

##### HTML/CSS

#### Data Flow

## Schedule

### Master Schedule

### Weekly Schedules

#### For past 4 weeks

## Map of Requirements to Implementation

### User Account

### List a Book for Sale

### Search for Books 

Searching for a book is a main feature of the Whitman Books Online service. A search bar will be prominently displayed on the home page and at the top of subpages, from which users can enter queries for the following attributes:

* Title
* Author
* Class
* Subject 

The search will query the database and receive back a list of relevant books. The search will include an autocomplete feature to predict search terms as the user enters them. Once the list of results is displayed, users will be able to filter by Popularity, Subject, Date Added, and Price to further narrow down their search.

### Reserve a Book

The process for reserving a book is as follows.

1. Locate book in database

2. Choose copy you wish to buy

3. Click "Buy" button, triggering launch of mail client to contact seller

4. Arrange to meet with seller outside of app

5. Book remains listed until seller closes the transaction

### Security Plan

Security questions within the application will likely be questions about authentication and user storage. While users will be stored in the database, our plan is to *not* store any authentication details, largely to minimize our security risks. This will be made possible by using Google OAuth 2.0 to identify users to the application, allowing us to only store something like an email address with which we can correlate Google users to application users. This will also allow us to limit logins to people with valid Whitman accounts.

Security from an operations perspective (treating the application as a black box) will have two primary components: security for the server from unauthorized users and security between the application and the user. The first will be provided for with standard server security measures: key-based ssh auth, a maximally locked-down firewall, etc. If we get the budget for the required EC2 instances, we could even host the frontend service on an edge server, leaving backend+DB on another instance locked down to the public. As for the security between the server and users, we will use HTTPS for all public connections, only allowing unencrypted HTTP URIs to redirect to their HTTPS counterparts. This should adequately provide security between the user and the application.

## Testing

The Front-End will use the Jasmine testing framework to write and run our tests. We will focus our tests on the functions that interact with our Back-End and other services, and will make sure all tests pass before opening pull requests to the master repo.

[Jasmine.js](https://jasmine.github.io/)

An example of the kind of test we would write.
```
describe("A suite is just a function", () => {
  var a;

  it("and so is a spec", () => {
    a = true;

    expect(a).toBe(true);
  });
});
```

### Methods

### Unit Testing

### User Testing
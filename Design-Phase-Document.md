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

#### Fuzzy Search for Lookups

#### Extending in C

### Classes

#### Diagram

### API

#### List of API Functions

## Documentation

### Diagrams

### Documentation Plan

#### Sphinx

We are using the [Sphinx Documentation Tool](http://www.sphinx-doc.org/en/stable/) and an associated [Read The Docs](http://whitman-books-online-documentation.readthedocs.io/) page that will be fleshed out as we build the application itself.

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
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

#### Component List

#### Component Structure and Primary Methods

## Back-End

### Infrastructure

### Databases

#### Frameworks

#### Information in the Database

#### Method of Collection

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
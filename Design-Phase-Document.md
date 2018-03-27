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

Following a team meeting, the respective team documenter will update the wiki with new tasks and a summary of the meeting itself. The following steps outline the process of adding information to the wiki
This document is intended to suggest to documentation team members how to update the wiki with new tasks after a meeting.

* Take notes from meeting  
  * Convert notes to [reStructuredText](http://www.sphinx-doc.org/en/master/rest.html)  
* Make a new wiki page or add to the one already created in `/docs/source/meeting-notes/`  
  * Meeting note file names should be named like so `YYYY-MM-DD.rst`, for example, `2018-01-30.rst`  
* For each task in the meeting notes, create a new GitHub issue  
  * Assign it to the person most responsible for it  
  * Add as much detail as possible from the meeting notes and specify any additional people working on that ticket  
  * Tag the issue with any relevant labels and add it to a milestone (if applicable)  
* Notify Kyler about anything that would affect the big-picture schedule  

![Meeting Structure](https://raw.githubusercontent.com/whitman-books-online/whitman-books-online/master/docs/images/meeting_structure.png)

Although the file structure has changed since the creation of the wiki flow chart below, the information on this image is still relevant in what each team's documenter should have in mind when writing team meeting notes.

![Wiki Organization](https://raw.githubusercontent.com/whitman-books-online/whitman-books-online/master/docs/images/wiki_flow_chart.png)

Below are the team roles that were decided upon on January 30th.

**Documentation Team Roles**  

Person | Responsibilities  
--- | ---  
Jeremy | team leader, wiki organizer  
Paul | front-end documenter  
Ian | back-end documenter  
Kirk | documentation documenter (so meta), wiki manager  
Kyler | schedule and issues manager  
Tyler | special documents writer  

## Schedule

### Master Schedule

### Weekly Schedules

#### For past 4 weeks

## Map of Requirements to Implementation

### User Account

### List a Book for Sale

### Search for Books 

### Reserve a Book

### Security Plan

## Testing

### Front End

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

### Back End

Backend will use the [`unittest`](https://docs.python.org/3/library/unittest.html) Python module to write unit tests. Just like front end, we will ensure that all back end tests pass before any merges into master. 
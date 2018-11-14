Requirements – This Application provided library book management system. To manage book lending or return, and users, and save all books information. 
describe the problem and the solution that is being presented
Design – outline the approach to the problem, show how the project is composed
Testing – how have you tested / demonstrated that this project solves the problem 
Reflection – evaluate the project and identify where its strengths / weaknesses lie 

What functionality does it provide?	
What problem are you solving?
Why does this software exist? 
What other, similar software is out there
If similar software exists, why write a new one?


# Requirements
## Overview
This project provided a book library operation system. The Application can manage user accounts, keep the book inventory, keeping track of book lending and return records, adding and deleting book information.

It can solve the problem of not having an efficient computerized system to manage large book inventory.

Specification
This project is a web-based service that uses RESTFUL APIs that support all features of book management operations: 

One can add, update and delete book in the inventory

One can search book by certain attributes such as author, release year range, genre

Once can search book by combining multiple attributes for more complex queries

Record book loan information

Remind book borrower to return book

Lookup book loan information

Add,remove and update notes about a particular book. 

As a web-based system, this Application requires database system to support Create, Read, Update and Delete(CRUD) operations for all 4 resources in the system: User, Book, BookList, Loan. It relies heavily on HTTP protocols and passing and reading JSON objects. 


Usage:

One can add, update and delete book in the inventory

One can search book by certain attributes such as author, release year range, genre

Once can search book by combining multiple attributes for more complex queries

Record book loan information

Remind book borrower to return book

Lookup book loan information

Add,remove and update notes about a particular book. 

## Performance
Problem Analysis
Design
Overview
Runtime Structure
Module Structure
## Testing
We simulated the virtual situation as the users. And tested all the functions. 
Strategy
Just test all functions together with different combinations. 
Results
All tests are passed.
Reflection
Evaluation
Lessons
Bugs and Limitations
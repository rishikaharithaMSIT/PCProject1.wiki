# Implementation of search

### What the search feature is intended to do?
Once a user has logged in, they should be taken to a page where they can search for a book. Users should be able to type in the ISBN number of a book, the title of a book, or the author of a book. After performing the search, your website should display a list of possible matching results, or some sort of message if there were no matches. If the user typed in only part of a title, ISBN, or author name, your search page should find matches for those as well!

### How can we implement this?

**The current status of project :** The user will be able to signup and login. On valid Login the user is redirected to home page, which shows a success message as of now.

This is a step-wise process on how the search feature can be implemented.
1. After the valid login, the user should see a page consisting of list of books and a search bar
2. We can use similar logic used to list users in admin page to list books in home page. Here, we can make use of grids and tables to display books.
 * Get all the records and store it a variable in function for home page (in this case it is index() function), send this 
   variable to home page
 * In home page loop through the data sent, from index function, to list the books.
3. Next, we should add a search bar on top of the page so that user can easily search for the book he/she wants. The user can enter a part of title, ISBN, or author name to search the book. Display "no matches found" if search results are empty. 
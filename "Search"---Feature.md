# Implementation of search

### What the search feature is intended to do?
Once a user has logged in, they should be taken to a page where they can search for a book. Users should be able to type in the ISBN number of a book, the title of a book, or the author of a book. After performing the search, your website should display a list of possible matching results, or some sort of message if there were no matches. If the user typed in only part of a title, ISBN, or author name, your search page should find matches for those as well!

### How can we implement this?

**The current status of project :** The user will be able to signup and login. On valid Login the user is redirected to home page, which shows a success message as of now.

This is a step-wise process on how the search feature can be implemented.
1. After the valid login, the user should see a page consisting of list of books and a search bar
2. We can use similar logic used to list users in admin page to list books in home page. Here, we can make use of grids and tables to display books.
   * Get all the records and store it a variable in function for home page (in this case it is index() function), send this variable to home page

       `queryResultSet = Books.query.all() - to fetch all records`

       `render_template("homePage.html", data=queryResultSet) -  to send data to home page`

   * In home page loop through the data sent, from index function, to list the books.
     Here, each book can be displayed in a table row, for this we can loop the"tr" tags in table.

3. Next, we should add a search bar on top of the page so that user can easily search for the book he/she wants. The user can enter a part of title, ISBN, or author name to search the book. Display "no matches found" if search results are empty. 
    * In homepage.html, add a form that consist of a text field to take search string and button to search
    * The form submission can happen through get or post method to index() function (the URL of the function is '/'). 
    * In the index() function, take the search text from form and can use it to query from database.
    * we can use %LIKE% database query to fetch matching records

              `data = Books.query.filter(or_(Books.isbn.like(query),Books.title.like(query),Books.author.like(query))).all()`


### Test cases
1. To test if the search is working with ISBN, title and author. One test case for each search.
2. To test if the user searches with empty input
3. To test when there are no matching results found in search.
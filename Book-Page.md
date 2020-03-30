## Design:
Soon after the user clicks on a book on the home page, will be redirected to the book page. On this page, the user will be able to see the details of a book and drop a review.

The details of the book that will be shown are as follows:
* Book Title
* Author
* Year of publication
* Text box to drop a review along with an "add review" button
* Reviews(if any)

There will be a navigation bar on the top with two options. One is to go back to the home page and the other one is to logout from the website.

## Implementation:
* When the user clicks on a specific book on the home page. It should redirect to another HTML page "book_details.html". The API call will be "/book_details?<ISBN>". With the help of the ISBN number, it is easy to get the book details and send it to the book_details.html page.
* Need to add a new route in application.py file.
* After retrieving the book details from the database, it will be displayed on the book page.
* The book title will be like a heading in the middle of the page. Author name and publication year below that with a smaller size. 
* Below that, by using a grid will be displaying the reviews(If there are any).

### Add a Review:
User can write the review in the text box and click on add on review. Reviews will be added to the database, 
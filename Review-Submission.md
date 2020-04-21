**Review Submission:** 
On the book page, users should be able to submit a review: consisting of a rating on a scale of 1 to 5, as well as a text component to the review where the user can write their opinion about a book. Users should not be able to submit multiple reviews for the same book.

* A button **Give your review** should be placed on the book page to allow the user to give review for a book. 
* When the user clicked the **Give your review** button for a particular book, then it checks in the data base whether the user had already submitted the review for this book. 
  1. If yes, it will display the message as **You have already submitted the review. Thank you!**
  2. Otherwise a link to **/review** should be opened for the user to submit the review for that book.
* A review form will contain a **rating** on a scale of 1 to 5 (radio button), a text component (text area) to write their **opinion** about a book and a submit button to save the details into the data base.

* To create this feature, we have to maintain a table with the username, book details, rating and review feedback (opinion about a book). Here we have to maintain the **username** and **isbn** as **primary key** for this table.

* Testing will be done by performing unit testing for this feature.
* **Feature**: Search
* **Feature Description** : Once a user has logged in, they should be taken to a page where they can search for a book. Users should be able to type in the ISBN number of a book, the title of a book, or the author of a book. After performing the search, your website should display a list of possible matching results, or some sort of message if there were no matches. If the user typed in only part of a title, ISBN, or author name, your search page should find matches for those as well!
***
* **Front-end:**
User will be displayed a LOGIN button, from which he logs in, creating a session. There will be a search option,which contains a SEARCH_BAR, where the user types the ISBN/title/author of the book depending upon his requirement. Next to the search bar, there will be a DROP_DOWN menu which helps the system to identify what the user gave in the search bar- whether a title/isbn/author. Then a SEARCH button will be provided. Once the request is sent, if the details are available, the book details are displayed. If not, then the error message "BOOK NOT FOUND!! ENTER OTHER BOOK DETAILS" will be displayed. 

* **Server-side**
Once the user sends request, it will be directed to the route  "/search". At the server end in order to process the request, two parameters are required- the user entered text and the text type which it belongs to. Then with these two details a backend search is performed to find whether the book details are there in the data base or not. If present then search_result.html  page will be rendered which contains all the matching details of the book.If requested book details are not present in the database, then search_error.html page will be displayed; which will display the message "REQUESTED BOOK DETAILS NOT FOUND" and also a redirecting button to the search option. 

* **Database model**
After being directed to the route "/search", based on the user parameters, database is accessed to find whether the book is present in the data base or not. If details are present, database will be accessed again to fetch all the details of the books which match with the search parameters. In the database, ISBN will be the primary key. 

* **Testing**
To review the functionality of this feature, log in with your credentials if you are already registered, if not register yourself. Then in the search bar, enter the details of the book which you want to search - you will be redirected to other page, depending upon the result, i.e., if details matched then list of books will be displayed, if not, a message will be displayed and you will have an option to search again. 
By the end of this, you will understand the complete functionality of what SEARCH feature will do.
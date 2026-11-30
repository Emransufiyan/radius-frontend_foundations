Test Table
 Field             Input Used     Expected Result     Actual Result
1. Empty fields     Empty.          blocked             blocked

2. Invalid email    mrxmry.com.     blocked             blocked

3. short username   Ali             blocked             blocked

4. invalid username Ali123          blocked             blocked

5. Date out of      before the      blocked             blocked
   range.           minimum allowed
                    day.

6. Number out of    300.            blocked             blocked
   Range.    

7. short password.  1234.           blocked.            blocked

8. Unchecked        unchecked.      blocked             blocked
   agreement            
   
GET -  It appends parameters directly to the URL as a query string, making requests bookmarkable
POST - It sends data hidden within the HTTP request body rather than the URL
submit is for submission sends form data to the server
reset is to clear the form
button does nothing by default

browser validation is not enough cuz the browser is entirely under the user's control, meaning client-side checks provide zero security guarantee and attackers can by easily by disabling Javascript
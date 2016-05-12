**Input:** This presenter takes a text input from the frontend of the form     
*Account - SalesRecNo - Service - Service Enhancement - format*

**Output:** CSV file exposed to the frontend, file should be placed into the logs directory.

Design  
------
- IS AN AbstractPresenterAction

##Flow

1. grab associated information based on the Sales record number and account.
2. create array of size 13
3. store information from 1. and passed in from user into the array.
4. call Winstock Rest API for weight.
5. store weight in array
6. send array to RoyalMailCSVGenerator specifying the file to create.
7. return value indicating success or failure.

##See Also
[[Model::royalMail::RoyalMailCSVGenerator|Model::royalMail::RoyalMailCSVGenerator]]
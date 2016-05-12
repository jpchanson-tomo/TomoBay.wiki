**Input:** array of Strings with each element in the array representing a column of the CSV file to be generated (see table below)

|Field Name          |Order|Format|Notes                                               |Data Source      |
|:------------------:|:---:|:----:|:--------------------------------------------------:|:---------------:|
|Service Reference   |  0  |n/a   |	SR1                                            |constant         |
|Service             |  1  |n/a   |available options: 24/48/SD500/SD1000/SD2500        |user             |
|Recipient           |  2  |n/a   |recipients name                                     |database         |
|Address Line 1      |  3  |n/a   |first address line                                  |database         |
|Address Line 2	     |  4  |n/a   |second address line                                 |database         |
|PostCode            |  5  |n/a   |recipients post code (must match with post town)    |database         |
|Post Town           |  6  |n/a   |recipients town must match with postcode            |database         |
|Country Code        |  7  |n/a   |GB                                                  |database         |
|Reference           |  8  |n/a   |(C or F or P) followed by invoice#                  |database         |
|Items               |  9  |n/a   |always 1                                            |constant         |
|Weight              |  10 |n/a   |the weight in grams of the invoice                  |winstock REST API|
|Service Enhancement |  11 |n/a   |SF (if signed for) OR leave blank                   |user             |
|Service Format      |  12 |n/a   |L (for letter) or P(for parcel)                     |user             |

**Output:** A CSV file in the location specified in the 

##Design  
- IS A CSVGenerator
- functionality to:
 1. set separators
 2. add a row of data to the CSV
 3. generate the CSV in a particular location using a specific encoding
 4. return a string representation of the object in its current state
 5. find the number of columns this CSV takes
- MUST validate inputs to the object

##USAGE
1. instantiate object
2. add data to CSV using `addrow(String[] row)` method.
3. change separators (optional), otherwise it will use default values ("","","","",....,"",)
4. generate the file `generate(String fileName, String filePath, String encoding)`

##See Also
[[presenters::presenterActions::concreteActions::GenerateRoyalMailCSV|presenters::presenterActions::concreteActions::GenerateRoyalMailCSV]]
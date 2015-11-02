# Input 
input file of n lines. Each line contains first name, last name, phone number, color, and zip code. 
## The different formats are -
Lastname, Firstname, (111)-111-1111, Color1, Zip1 
Firstname Lastname, Color2, Zip3, 111 111 1111 
Firstname, Lastname, Zip2, 111 111 1111, Color3
# Output
JSON representation indented with two spaces and the keys sorted in ascending order. Successfully processed lines added to “entries” key. Unprocessed lines should be associated with the “errors” key. 
## Example
{ 
 "entries": [ 
 { 
 "color": "yellow", 
 "firstname": "James", 
 "lastname": "Murphy", 
 "phonenumber": "018-154-6474", 
 "zipcode": "83880" 
 }, 
 { 
 "color": "yellow", 
 "firstname": "Booker T.", 
 "lastname": "Washington", 
 "phonenumber": "373-781-7380", 
 "zipcode": "87360" 
 } 
 ], 
 "errors": [ 
 1, 
 3 
 ] 
}
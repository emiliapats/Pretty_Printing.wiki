# Input 
input file of n lines. Each line contains “entry” information, which consists of a first name, last name, phone number, color, and zip code. 
The order and format of these lines vary in three separate ways. The three different formats are as follows: 
Lastname, Firstname, (111)-111-1111, Color1, Zip1 
Firstname Lastname, Color2, Zip3, 111 111 1111 
Firstname, Lastname, Zip2, 111 111 1111, Color3
# Output
The program should write a valid, formatted JSON object out to result.out. The JSON representation should be indented with two spaces and the keys should be sorted in ascending order. Successfully processed lines should result in a normalized addition to the list associated with the “entries” key. For lines that were unable to be processed, a line number i (where 0 ≤ i < n) for each faulty line should be appended to the list associated with the “errors” key. 
The “entries” list should be sorted in ascending alphabetical order by (last name, first name).

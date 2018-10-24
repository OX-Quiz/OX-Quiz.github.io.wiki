To ensure a fast way to access the searched answer we use a system we call 'Condensed Question'.
This is, removing all non-letter and non-digit characters from the question (only A-Z and 0-9), every first letter of a word in lowercase.

Example:
- Question: "**C**armen" **i**s **a**n **o**pera.
- Condensed: ciao
- Question: **1** **b**yte **e**quals **8** **b**its.
- Condensed: 1be8b

We are indexing the first 7 words and its prefixes by now, which means that you don't have to type in all 7 characters, the answer is shown for less, but the first 5 matching answers are shown and the searched one may not be under the first 5.

Example:
- You have Questions with the constensed verstion of "ciatoct" and "citatte"
- "ci" would print both answers, since both keys starting with "ci"
- "cia" would print the first answer
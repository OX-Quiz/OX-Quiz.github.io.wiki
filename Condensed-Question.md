Condensed Question
==================

To ensure a fast way to access the searched answer we use a system we call 'Condensed Question'.
This is, removing all non-letter characters from the question (only A-Z), every first letter of a word in lowercase.

Example:
- Question: "**C**armen" **i**s **a**n **o**pera.
- Condensed: ciao

We are indexing the first 7 words and its prefixes by now, which means that you don't have to type in all 7 characters, the answer is shown for less, if the key is unique.

Example:
- You have Questions with the constensed verstion of "ciatoct" and "citatte"
- "ci" would give no result, since both keys starting with "ci"
- "cia" would print the first answer
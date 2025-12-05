# misttech

Mod26

The challenge itself has an ROT13 in it
So I decoded it using this in the terminal command
echo "flag" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
A to N 
Z to M and so on
which would replace every letter with 13 letters after it.


13

This challenge as well solved similar to the first one
echo "flag" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
As this question required shifting by 13 letters.


Interencdec

This was a base64 code so I decoded it with
echo "text" | base64 -d

which then gave another base64 code and the same method was repeated but with the new output
echo "output from the first try" | base64 -d

the next output would appear to be a ceaser cipher, where every letter was made to shift by 19 positions by 
echo "flag" | tr 'A-Za-z' 'T-ZA-St-za-s'
A to T
Z to S and so on.



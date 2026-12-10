# EX

```text
EX. NO:2 IMPLEMENTATION OF PLAYFAIR CIPHER
Name:THILAK RAJ P(212224040353)
Date:10/11/2026
AIM:
To write a C program to implement the Playfair Substitution technique.
DESCRIPTION:
The Playfair cipher starts with creating a key table. The key table is a 5×5 grid of letters that will act as the key for encrypting your plaintext. Each of the 25 letters must be unique and one letter of the alphabet is omitted from the table (as there are 25 spots and 26 letters in the alphabet).
To encrypt a message, one would break the message into digrams (groups of 2 letters) such that, for example, "HelloWorld" becomes "HE LL OW OR LD", and map them out on the key table. The two letters of the diagram are considered as the opposite corners of a rectangle in the key table. Note the relative position of the corners of this rectangle. Then apply the following 4 rules, in order, to each pair of letters in the plaintext:
If both letters are the same (or only one letter is left), add an "X" after the first letter
If the letters appear on the same row of your table, replace them with the letters to their immediate right respectively
If the letters appear on the same column of your table, replace them with the letters immediately below respectively
If the letters are not on the same row or column, replace them with the letters on the same row respectively but at the other pair of corners of the rectangle defined by the original pair.
ALGORITHM:
STEP-1: Read the plain text from the user.
STEP-2: Read the keyword from the user.
STEP-3: Arrange the keyword without duplicates in a 5*5 matrix in the row order and fill the remaining cells with missed out letters in alphabetical order. Note that ‘i’ and ‘j’ takes the same cell.
STEP-4: Group the plain text in pairs and match the corresponding corner letters by forming a rectangular grid.
STEP-5: Display the obtained cipher text.
Program:
#include <stdio.h>
#include <string.h>
#include <ctype.h>
int main() {
char key[100], text[100], matrix[5][5], used[26] = {0};
int i, j, k = 0, r1, c1, r2, c2;
printf("Enter keyword: ");
scanf("%s", key);
printf("Enter plaintext: ");
scanf("%s", text);
for (i = 0; key[i]; i++) {
char ch = tolower(key[i]);
if (ch == 'j') ch = 'i';
if (ch >= 'a' && ch <= 'z' && !used[ch - 'a']) {
matrix[k / 5][k % 5] = ch;
used[ch - 'a'] = 1;
k++;
}
}
used['j' - 'a'] = 1;
for (i = 0; i < 26; i++) {
if (!used[i]) {
matrix[k / 5][k % 5] = 'a' + i;
k++;
}
}
printf("\nKey Matrix:\n");
for (i = 0; i < 5; i++) {
for (j = 0; j < 5; j++)
printf("%c ", matrix[i][j]);
printf("\n");
}
char plain[200], cipher[200];
k = 0;
for (i = 0; text[i]; i++) {
char ch = tolower(text[i]);
if (ch == 'j') ch = 'i';
if (isalpha(ch)) plain[k++] = ch;
}
plain[k] = '\0';
int len = 0;
for (i = 0; i < k; i++) {
char a = plain[i];
char b = (i + 1 < k) ? plain[i + 1] : 'x';
if (a == b) b = 'x';
else i++;
for (r1 = 0; r1 < 5; r1++)
for (c1 = 0; c1 < 5; c1++) {
if (matrix[r1][c1] == a) goto found1;
}
found1:
for (r2 = 0; r2 < 5; r2++)
for (c2 = 0; c2 < 5; c2++) {
if (matrix[r2][c2] == b) goto found2;
}
found2:
if (r1 == r2) {
cipher[len++] = matrix[r1][(c1 + 1) % 5];
cipher[len++] = matrix[r2][(c2 + 1) % 5];
}
else if (c1 == c2) {
cipher[len++] = matrix[(r1 + 1) % 5][c1];
cipher[len++] = matrix[(r2 + 1) % 5][c2];
}
else {
cipher[len++] = matrix[r1][c2];
cipher[len++] = matrix[r2][c1];
}
}
cipher[len] = '\0';
printf("\nCipher Text: %s\n", cipher);
return 0;
}
Output:
RESULT:
The program is executed successfully
```

## Sample output

![Sample output](images/output.svg)

*Illustrative sample run for reference; the source PDFs did not contain an output screenshot.*

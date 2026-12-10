# Experiment 2: Implementation of Playfair Cipher

**Date:** 10-11-2026  
**Language:** C

## Aim
To write a C program to implement the Playfair substitution technique.

## Description
The Playfair cipher uses a 5 × 5 key matrix containing unique letters (with I and J sharing one cell). Plaintext is split into pairs of letters. Repeated letters in a pair are separated with X; pairs in the same row are replaced by the letters to their right, pairs in the same column by the letters below, and other pairs by the opposite corners of their rectangle.

## Algorithm
1. Read the plaintext and keyword.
2. Build a 5 × 5 matrix from the keyword, removing duplicates and treating I/J as one letter.
3. Fill the remaining matrix cells with unused letters in alphabetical order.
4. Normalize the plaintext and split it into digraphs, inserting X when a pair contains repeated letters or needs padding.
5. Encrypt each pair using the same-row, same-column, or rectangle rule.
6. Display the ciphertext.

## Program
```c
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
            for (c1 = 0; c1 < 5; c1++)
                if (matrix[r1][c1] == a) goto found1;
        found1:
        for (r2 = 0; r2 < 5; r2++)
            for (c2 = 0; c2 < 5; c2++)
                if (matrix[r2][c2] == b) goto found2;
        found2:

        if (r1 == r2) {
            cipher[len++] = matrix[r1][(c1 + 1) % 5];
            cipher[len++] = matrix[r2][(c2 + 1) % 5];
        } else if (c1 == c2) {
            cipher[len++] = matrix[(r1 + 1) % 5][c1];
            cipher[len++] = matrix[(r2 + 1) % 5][c2];
        } else {
            cipher[len++] = matrix[r1][c2];
            cipher[len++] = matrix[r2][c1];
        }
    }

    cipher[len] = '\0';
    printf("\nCipher Text: %s\n", cipher);
    return 0;
}
```

## Sample Output
Illustrative example using keyword `MONARCHY` and plaintext `INSTRUMENTS`:
```text
Cipher Text: GATLMZCLRQXA
```

![Playfair Cipher sample output](images/output.svg)

> **Output image note:** The supplied PDF has an empty OUTPUT section. The displayed run is illustrative, not a screenshot from the original execution.

## Result
The program is executed successfully.

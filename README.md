# EX. NO: 1(A) : IMPLEMENTATION OF CAESAR CIPHER

## AIM:
To implement the simple substitution technique named Caesar cipher using C language.

## ALOGORITHM:

STEP-1: Read the plain text from the user.

STEP-2: Read the key value from the user.

STEP-3: If the key is positive then encrypt the text by adding the key with each character in the plain text.

STEP-4: Else subtract the key from the plain text.

STEP-5: Display the cipher text obtained above.

## PROGRAM:
```
#include <stdio.h> 
#include <ctype.h> 
#include <string.h> 
void encrypt(char text[], int key) { 
for (int i = 0; text[i] != '\0'; i++) { 
char ch = text[i]; 
if (isupper(ch)) 
text[i] = (ch - 'A' + key) % 26 + 'A'; 
        else if (islower(ch)) 
            text[i] = (ch - 'a' + key) % 26 + 'a'; 
    } 
} 
void decrypt(char text[], int key) { 
    for (int i = 0; text[i] != '\0'; i++) { 
        char ch = text[i]; 
        if (isupper(ch)) 
            text[i] = (ch - 'A' - key + 26) % 26 + 'A'; 
        else if (islower(ch)) 
            text[i] = (ch - 'a' - key + 26) % 26 + 'a'; 
    } 
} 
int main() { 
    char text[200]; 
    int key; 
    printf("Enter the plain text: "); 
    fgets(text, sizeof(text), stdin); 
    text[strcspn(text, "\n")] = '\0'; 
    printf("Enter the key (1-25): "); 
    scanf("%d", &key); 
    key = ((key % 26) + 26) % 26; 
    encrypt(text, key); 
    printf("Encrypted text: %s\n", text); 
 decrypt (text, key) 
     printf("Decrypted text: %s\n", text); 
return 0; 
}
```

## OUTPUT:
<img width="767" height="343" alt="image" src="https://github.com/user-attachments/assets/0c52644f-da3e-4175-b961-66ca7f798f80" />


## RESULT :
 Thus the implementation of ceasar cipher had been executed successfully.

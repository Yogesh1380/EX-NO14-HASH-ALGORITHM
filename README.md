# EXP-14 : HASH ALGORITHM

# Name : Yogesh D
# Register No : 212224040371

# AIM:
 To implement HASH ALGORITHM

# ALGORITHM:

1. Hash Algorithm is used to convert input data (message) into a fixed-size string, typically a hash value, which uniquely represents the original data.

2. Initialization:
   - Choose a hash function \( H \) (e.g., SHA-256, MD5, etc.).
   - The message \( M \) to be hashed is input.

3. Message Preprocessing:
   - Break the message \( M \) into fixed-size blocks. If necessary, pad the message to make it compatible with the block size required by the hash function.
   - For example, in SHA-256, the message is padded to ensure that its length is a multiple of 512 bits.

4. Hash Calculation:
   - Process the message block by block, applying the hash function \( H \) iteratively to produce an intermediate hash value.
   - For SHA-256, each block is processed through a series of logical operations, bitwise manipulations, and modular additions.

5. Output:
   - After all blocks are processed, the final hash value (digest) is produced, which is a fixed-size output (e.g., 256-bit for SHA-256).
   - The resulting hash is unique to the input message, meaning even a small change in the message will result in a completely different hash.

6. Security: The strength of the hash algorithm lies in its collision resistance, ensuring that it is computationally infeasible to find two different messages that produce the same hash value.


# Program:
```c


#include <stdio.h>
#include <string.h>

int main()
{
    char msg[100];
    unsigned char hash = 0;
    unsigned int received;

    printf("Enter message: ");
    scanf("%99s", msg);

    for (int i = 0; msg[i] != '\0'; i++)
    {
        hash ^= msg[i];
        hash += msg[i];
    }

    printf("Computed Hash: %02X\n", hash);

    printf("Enter received hash (hex): ");
    scanf("%x", &received);

    if (hash == received)
        printf("Hash Verification Successful");
    else
        printf("Hash Verification Failed");

    return 0;
}


```
# Output:

<img width="721" height="187" alt="image" src="https://github.com/user-attachments/assets/a0fbb67f-9ead-48e5-8fe7-1f8a71bfb9f0" />


# Result:
The program is executed successfully.

#include <stdio.h>
#include <string.h>
#include <stdbool.h>

bool isPrefixString(char* s, char** words, int wordsSize) {
    int pos = 0;
    int n = strlen(s);

    for (int i = 0; i < wordsSize; i++) {
        for (int j = 0; words[i][j] != '\0'; j++) {
            if (pos >= n || s[pos] != words[i][j]) {
                return false;
            }
            pos++;
        }
        if (pos == n) {
            return true;
        }
    }
    return false;
}

int main() {
    char s[] = "iloveleetcode";
    char* words[] = {"i", "love", "leetcode", "apples"};
    int wordsSize = 4;

    if (isPrefixString(s, words, wordsSize)) {
        printf("true\n");
    } else {
        printf("false\n");
    }
    return 0;
}

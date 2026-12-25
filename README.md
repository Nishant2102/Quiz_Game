# Timed quiz in C

Choose history, geography or general knowledge and one of two difficulty levels. Answers are scored locally.

```bash
gcc -std=c11 Quiz_game.c -o quiz
./quiz
```

Enter a display name and age, then press S to start or E to exit. Use a nickname for practice. The program appends completed scores to a local score.txt file that Git ignores.

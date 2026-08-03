# Experiment 7: Generate Three Address Code using LEX and YACC

## Aim
To write a program using FLEX and BISON to generate three-address code (TAC) for a simple arithmetic expression.

## Files
- `tac.l` — FLEX source file (tokenizer)
- `tac.y` — BISON source file (parser & TAC generator)

## How to Compile and Run
```bash
flex tac.l
bison -d tac.y
gcc tac.tab.c lex.yy.c -o tac -lfl
./tac
```

## Expected Output
```
Enter the expression:
a = b + c * d
t1 = c * d
t2 = b + t1
a = t2
```

### Explanation
For input `a = b + c * d`:
1. `c * d` is evaluated first due to operator precedence, generating temporary variable `t1 = c * d`.
2. `b + t1` is evaluated next, generating temporary variable `t2 = b + t1`.
3. Finally, assignment `a = t2` completes the three-address code generation.

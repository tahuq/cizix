# cizix examples

Worked examples for cizix: each one shows a small input with a ext lint problem and the exact report it produces.

## Example 1

```
$ cizix sample1.txt
cizix: type 1: ok (ext lint)
```

Exit status: 0.

## Example 2

```
$ cizix sample2.txt
cizix: type 2: fix (ext lint)
```

Exit status: 1.

## Example 3

```
$ cizix sample3.txt
cizix: type 3: warn (ext lint)
```

Exit status: 1.


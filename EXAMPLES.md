# qizec examples

Worked examples for qizec: each one shows a small input with a schema guard problem and the exact report it produces.

## Example 1

```
$ qizec sample1.txt
qizec: element 1: fix (schema guard)
```

Exit status: 1.

## Example 2

```
$ qizec sample2.txt
qizec: element 2: fix (schema guard)
```

Exit status: 1.

## Example 3

```
$ qizec sample3.txt
qizec: element 3: ok (schema guard)
```

Exit status: 0.


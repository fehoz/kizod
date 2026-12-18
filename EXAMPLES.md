# kizod examples

Worked examples for kizod: each one shows a small input with a spf audit problem and the exact report it produces.

## Example 1

```
$ kizod sample1.txt
kizod: record 1: ok (spf audit)
```

Exit status: 0.

## Example 2

```
$ kizod sample2.txt
kizod: record 2: fix (spf audit)
```

Exit status: 1.

## Example 3

```
$ kizod sample3.txt
kizod: record 3: warn (spf audit)
```

Exit status: 1.


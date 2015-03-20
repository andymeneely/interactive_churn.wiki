## Getting a list of revisions (SHA-1)
Here is described some git commands, its similarities, and benchmark. Commands are executed within [Linux Kernel repository](https://github.com/torvalds/linux).

```
$ git checkout tag 4.0-rv3
```
#### 1. Using `git rev-list`
```
$ time git rev-list HEAD | wc -l
506186
  
real	0m6.811s
user	0m6.885s
sys	0m2.585s
```
#### 2. Using `git log`
```
$ time git log --pretty=format:"%H" HEAD | wc -l
506185
  
real	0m7.900s
user	0m7.629s
sys	0m2.506s
```
**Differences:**
* The `git log` command does not insert a newline at end of file, whereas `git rev-list` does.
```
$ git rev-list HEAD > rev.txt
$ git log --pretty=format:"%H" HEAD > log.txt
$ diff rev.txt log.txt
506186c506186
< 1da177e4c3f41524e886b7f1b8a0c1fc7321cac2
---
> 1da177e4c3f41524e886b7f1b8a0c1fc7321cac2
\ No newline at end of file
```
* When benchmarking both commands within Linux Kernel repository, it can be seen that `git rev-list` is faster.
* Note that when counting lines, `git log` command returns one revision less, this might be because of the missing newline at the end.

## Using --reverse option
```
$ time git rev-list --reverse HEAD | wc -l
506186

real	0m5.733s
user	0m5.071s
sys	0m1.082s
```

```
$ time git log --pretty=format:"%H" --reverse HEAD | wc -l
506185

real	0m6.840s
user	0m5.947s
sys	0m1.692s
```
When using reverse, the execution seems to be faster with both commands.


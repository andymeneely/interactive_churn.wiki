# Implementation caveats

## Automated tests

### Sample repo

The git submodule for the sample repo for testing purposes is no complete. We need more rich sample to test against. 

### Regular expressions and text encoding:

There some potential problem with encoding that could result in avoid matching the same author if different commits have different encoding systems. It is apparently fixed with:
```{ruby}
Open3.popen3(GIT_CMD + sub_cmd) do |i, o, e, t|
  o.set_encoding 'ISO-8859-1'
  result = o.read
  error = e.read
  raise StandardError, error unless (t.value.success? or error.empty?)
  result
end
```
But I made some changes in specs to make them pass, i.e. my name `Héctor Valdecantos` has to be written as  `HÃ©ctor Valdecantos`. I have found weird names, even empty names.

### Execution time

There is a big different in time when executing regular churn and interactive churn because of the use of `git blame` command that is time consuming. For example, running ichurn in git project (https://github.com/git/git.git):

```
$ time ichurn master -- '*.c' '*.h'
Commits:        12374
Standard churn: 308260
Deletions:      93251
Insertions:     215009

real	0m32.461s
user	0m33.718s
sys	0m0.223s
```

```
$ time ichurn --interactive-lines master -- "'*.c'" "'*.h'"
Commits:            18975
Interactive churn: 186970
Self churn:         67966
Authors affected:   24594

real	21m54.310s
user	20m45.708s
sys	1m14.195s
```

We can see the big difference when computing regular churn and interactive churn.

### Churn and interactive churn

the current design does not allow to compute regular churn and interactive churn at the same time, they are mutually exclusive option. It shouldn't be hard to make possible to compute both at the same time.

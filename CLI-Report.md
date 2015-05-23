# ichurn help

## How ichurn command line interface can be used:

There is a mini help that you can read when passing `-h` option

```
$ ichurn -h
churn [--affected-lines | --interactive-lines] [--json] [any git param]
Command line that returns churn related metrics.
        --json                       Return metric in json format
        --affected-lines             Compute affected lines
        --interactive-lines          Compute interactive lines
```
## Options for [any git param]:

These are option to filter by branch or revision, and files, for example:

#### ichurn without parameter:
```
$ ichurn
Commits:        117
Standard churn: 5769
Deletions:      2355
Insertions:     3414
```
Running ichurn without parameters would be computed for all files in the current branch.

#### ichurn with parameters:
```
$ ichurn master -- "'*.rb'"
Commits:        109
Standard churn: 5321
Deletions:      2204
Insertions:     3117
```
Running ichurn with parameters like branch and file extension would be computed, in this case, for this type of file the master branch. We can see that there is less commits because we are only considering ruby files. There might be some commit in the history that introduces changes in text files or other type of files.
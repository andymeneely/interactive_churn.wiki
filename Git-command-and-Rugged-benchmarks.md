## Benchmarks comparing `git blame` and Rugged gem
The following benchmarks were computed in https://github.com/git/git.git repo at v2.3.0 with 38587 commits.

#### 1. Git log benchmark

https://github.com/libgit2/rugged/issues/343

#### 2. Git blame benchmark
* Using `git blame` 
```
$ time git blame merge.c -L 53,55  | cat
db699a8a (Nguyễn Thái Ngọc Duy 2012-10-26 22:53:49 +0700 53) 	struct tree_desc t[MAX_UNPACK_TREES];
03b86647 (Nguyễn Thái Ngọc Duy 2014-06-13 19:19:23 +0700 54) 	int i, nr_trees = 0;
db699a8a (Nguyễn Thái Ngọc Duy 2012-10-26 22:53:49 +0700 55) 	struct dir_struct dir;

real	0m0.169s
user	0m0.150s
sys	0m0.022s
```

* Using Rugged

```ruby
require 'rugged'

repo = Rugged::Repository.new('/home/hector/work/git/git')
blame = Rugged::Blame.new(
          repo, "merge.c",
          :min_line => 53, :max_line => 55,
          :newest_commit => '9874fca7122563e28d699a911404fc49d2a24f1c') # passing the tag "v2.3.0" doesn't work

blame.each do |line|
  p line
end
```
```
$ time ruby blame.rb 
{:lines_in_hunk=>1, :final_commit_id=>"db699a8a1f2c8063620efae41e66786c11a31d8f", :final_start_line_number=>53, :final_signature=>{:name=>"Nguyễn Thái Ngọc Duy", :email=>"pclouds@gmail.com", :time=>2012-10-26 22:53:49 +0700}, :orig_commit_id=>"db699a8a1f2c8063620efae41e66786c11a31d8f", :orig_path=>"merge.c", :orig_start_line_number=>68, :orig_signature=>{:name=>"Nguyễn Thái Ngọc Duy", :email=>"pclouds@gmail.com", :time=>2012-10-26 22:53:49 +0700}, :boundary=>false}
{:lines_in_hunk=>1, :final_commit_id=>"03b86647722f11ccc321cd7279aa49b811d17cc2", :final_start_line_number=>54, :final_signature=>{:name=>"Nguyễn Thái Ngọc Duy", :email=>"pclouds@gmail.com", :time=>2014-06-13 19:19:23 +0700}, :orig_commit_id=>"03b86647722f11ccc321cd7279aa49b811d17cc2", :orig_path=>"merge.c", :orig_start_line_number=>69, :orig_signature=>{:name=>"Nguyễn Thái Ngọc Duy", :email=>"pclouds@gmail.com", :time=>2014-06-13 19:19:23 +0700}, :boundary=>false}
{:lines_in_hunk=>1, :final_commit_id=>"db699a8a1f2c8063620efae41e66786c11a31d8f", :final_start_line_number=>55, :final_signature=>{:name=>"Nguyễn Thái Ngọc Duy", :email=>"pclouds@gmail.com", :time=>2012-10-26 22:53:49 +0700}, :orig_commit_id=>"db699a8a1f2c8063620efae41e66786c11a31d8f", :orig_path=>"merge.c", :orig_start_line_number=>70, :orig_signature=>{:name=>"Nguyễn Thái Ngọc Duy", :email=>"pclouds@gmail.com", :time=>2012-10-26 22:53:49 +0700}, :boundary=>false}
Done

real	0m1.264s
user	0m1.187s
sys	0m0.068s
```
This page can control how the libyaml repository gets tested against the yaml-test-suite.

It can be edited by anyone to match a commit in the [libyaml](https://github.com/yaml/libyaml/) repository to a commit in the [yaml-test-suite](https://github.com/yaml/yaml-test-suite) repository.
The test-suite commit should be a commit from the `data` branch of that repository.

Just add a line to the code block below.
Order doesn't matter. See full details [here](https://github.com/yaml/libyaml/blob/run-test-suite/ReadMe.md).

```
libyaml commit.......................... yaml-test-suite data branch commit...... notes...................................
8839f018404dc7a30d72d66591ffa9145e233495 93484a6b4659093538f5114377c0553668e2fd2f 2020/05/27 @ingydotnet Example entry
```
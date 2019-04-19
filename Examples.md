# Examples

Contents:
1. `node asux.js yaml ..`
2. `node asux.js aws cfn ..`

# Examples - YAML

First things first .. ..
1. See [https://github.com/org-asux/org.ASUX.yaml/wiki](https://github.com/org-asux/org.ASUX.yaml/wiki) for full details / specs, especially all your questions re: HOW POWERFUL the RegExp feature is!
2. hyphen ('-') implies both stdin/stdout - <b>based on context</b> - whether for `-i/--inputfile` or for `-o/--outputfile`.

Warning: I'm assuming Node.JS is preferred by everyone - over /bin/sh.  If you prefer typing less + prefer /bin/sh, then simply do nottype `node` as the first word in the examples below.

- `node asux.js yaml --read --yamlpath "paths.**.responses.200" -i - -o -`
- `node asux.js yaml --list --yamlpath "paths.*.(get|put|post).responses.200" -i - -o -`
- `node asux.js yaml --delete --yamlpath "paths.*.*.responses.200" -i $cwd/src/test/my-petstore.yaml -o /tmp/output2.yaml`
- `node asux.js yaml --replace `<b>`"new rhs SIMPLE-string value"`</b>` --yamlpath "paths.*.(get|put|post).responses.200" -i - -o /tmp/new.yaml`
- `node asux.js yaml --replace `<b>`@/path/to/file/repltxt.yaml`</b> &nbsp; &nbsp; `--yamlpath 'paths.*.(get|put|post).responses.200' -i ~/Documents/myinput.yaml -o new.yaml`


# Examples - AWS CloudFormation

(Coming soon)

[EoPg]
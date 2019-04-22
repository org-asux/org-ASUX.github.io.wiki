# Examples

Contents:
1. `node asux.js yaml ..`
2. `node asux.js aws cfn ..`

# Examples - YAML

First things first .. ..
1. See [https://github.com/org-asux/org.ASUX.yaml/wiki](https://github.com/org-asux/org.ASUX.yaml/wiki) for full details / specs, especially all your questions re: HOW POWERFUL the RegExp feature is!
2. hyphen ('-') implies both stdin/stdout - <b>based on context</b> - whether for `-i/--inputfile` or for `-o/--outputfile`.

Warning: I'm assuming Node.JS is preferred by everyone - over /bin/sh.  If you prefer typing less + prefer /bin/sh, then simply do nottype `node` as the first word in the examples below.

- `node asux.js yaml read --yamlpath "paths.**.responses.200" -i - -o -`
- `node asux.js yaml list --yamlpath "paths.*.(get|put|post).responses.200" -i - -o -`
- `node asux.js yaml delete --yamlpath "paths.*.*.responses.200" -i $cwd/src/test/my-petstore.yaml -o /tmp/output2.yaml`
- `node asux.js yaml replace `<b>`"new rhs SIMPLE-string value"`</b>` --yamlpath "paths.*.(get|put|post).responses.200" -i - -o /tmp/new.yaml`
- `node asux.js yaml replace `<b>`@/path/to/file/repltxt.yaml`</b> &nbsp; &nbsp; `--yamlpath 'paths.*.(get|put|post).responses.200' -i ~/Documents/myinput.yaml -o new.yaml`
- `node asux.js yaml macro /tmp/props.txt --yamlpath 'any-junk-here' --inputfile /tmp/input.yaml -o /tmp/out.yaml`
<br>(Apologies: For now, provide any junk value to `--yamlpath` for `macro` command also.  Need to improve code, so that, `--yamlpath` is required ONLY for all other commands)
     - All variable-expressions in `input.yaml` file should be `${ASUX::XYZABC}`<br>The `props.txt` file should have an entry like: `XYZABC=somethingsomething`<br>Any other expression WITHOUT the `ASUX::` PREFIX are left untouched
     - EXAMPLE contents of `/tmp/props.txt` and  `/tmp/input.yaml` are below.

```
## Java Properties file props.txt.  The format is: Key=Value
Key101=SHORTVALUE101
Key202="LOOOOOOOOOONG VALUE 202"
```

```
# YAML file: input.yaml
swagger: "${version}"   ## Note this line will Not be affected by the macro.  There is NO ASUX:: prefix
paths:
  /${URL}:         ## Note this line ALSO will Not be affected by the macro.  There is NO ASUX:: prefix
    put:
      responses:
        "${ASUX::Key202}":
          description: ${ASUX::Key101}

```

# Examples - AWS CloudFormation

(Coming soon)

[EoPg]
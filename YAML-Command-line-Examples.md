# Examples

### Page Contents:
- YAML-Path RegExp Patterns
- Examples - [yaml READ/QUERY ..](#user-content-read-or-query-yaml-files)
- Examples - [yaml LIST ..](#list-all-matching-keysrhs-of-yaml-files)
- Examples - [yaml DELETE ..](#user-content-delete-entries-within-yaml-files-based-on-pattern)
- Examples - [yaml REPLACE ..](#user-content-replace-entries-within-yaml-files)
- Examples - [yaml MACRO ..](#user-content-substitute-or-evaluate-macro-expressions-in-yaml)
- Examples - [yaml batch ..](#user-content-run-a-batch-of-yaml-commands)

-------------------------------
# Quick Examples and Key points

First things first .. ..
1. See [https://github.com/org-asux/org-ASUX.github.io/wiki/YAML-Path-Pattern-RegularExpressions](https://github.com/org-asux/org-ASUX.github.io/wiki/YAML-Path-Pattern-RegularExpressions) for full details / specs, especially all your questions re: HOW POWERFUL the RegExp feature is!
2. hyphen ('-') implies both stdin/stdout - <b>based on context</b> - whether for `-i/--inputfile` or for `-o/--outputfile`.

ATTENTION: I'm assuming Node.JS is preferred by everyone - over /bin/sh.
<br>If you prefer typing less + prefer /bin/sh, then simply do nottype `node` as the first word in the examples below.
<br>Also, you should add the folder containing `asux` or `asux.js` into your PATH.

- `node asux.js yaml read 'paths|**|responses|200' --delimiter '|' -i - -o -`
   - <b>Warning: For delimiters</b> like pipe `|` or backslash `\` .. be VERY careful.<br>Choose safer alternatives like COMMA, PERIOD/DOT, SLASH, HYPHEN, TAB, .. ..
- `asux.js yaml list 'paths,*,(get|put|post),responses,200' --delimiter ',' -i - -o -`
- `asux.js yaml delete 'paths.*.*.responses.200' -i $cwd/src/test/my-petstore.yaml -o /tmp/output2.yaml`
- `asux.js yaml replace 'paths.*.(get|put|post).responses.200' `<b>`'new rhs SIMPLE-string value'`</b>` -i - -o /tmp/new.yaml`
- `asux.js yaml replace 'paths.*.(get|put|post).responses.200' `<b>`@/path/to/file/repltxt.yaml`</b> &nbsp; &nbsp; ` -i ~/Documents/myinput.yaml -o new.yaml`

-------------------------------
# Read or Query YAML files

Example: `asux read 'paths.*.*.responses.200' -i - -o -`

Note: the hyphen/`-` for input-file cmdline-argument means: pipe the output of another command, to become input for this (as System.in for this command).<br/>
Note: the hyphen/`-` for output-file cmdline-line argument means: write to console/terminal/System.out.

The output produced is the RHS (right-hand-side) of the colon/':' character of the matching line <b>within the YAML input(file)</b>.  Why do I specifically point that out?  Well!  Compare it with the output produced by the <code>list</code> command below!

Simply run: <b>`asux.js yaml`</b>  -- it will show all command line options supported.

-------------------------------
# List all matching Keys/RHS of YAML files

Example: `java org.ASUX.yaml.Cmd list 'paths.*.(get|put|post).responses.200' -i - -o -`

Note: see section above for "_Read/Query YAML files_" - for help with command-line options.

The output produced is the LHS of the colon/':' character of the matching line in the YAML file.  Why do I specifically point that out?  Well!  Compare it with the output produced by the <code>read/query</code> command above!

The output is all exact YAML paths within the YAML-file-input, that matched the YAML-Path-Pattern.  You can then iterate through this output-list, and do surgically-precise specific actions (well beyond just simply querying YAML files).

-------------------------------------
# Delete entries within YAML files based on pattern
Example: `asux delete  'paths.*.*.responses.200' -i - -o /tmp/new.yaml`

Note: see section above for "<em>Read or Query YAML files</em>" - for help with command-line options.

-------------------------------
# REPLACE entries within YAML files

Example #1:
<br>`asux.js replace `<b>`'new rhs SIMPLE-string value'`</b>` 'paths.*.*.responses.200' -i - -o /tmp/new.yaml`

Note: see section above for "<em>Read/Query YAML files</em>" - for help with command-line options.

Example #2: Alternate way to do it, using the very simple <a href='https://github.com/org-asux/org.ASUX'>org.ASUX</a> cmd-line based project:

`$ asux yaml replace 'paths.*.(get|put|post).responses.200'  `<b>`@/path/to/file/repltxt.yaml`</b>` -i ~/Documents/myinput.yaml -o new.yaml`

<b>ATTENTION</b>: Did you notice the `@` as the <b>1st-character</b> in the value of the cmd-line argument `--replace`, in the line above?  Are you able to tell the difference vs. the 1st example above?

The file <code>$cwd/repltxt.yaml</code> should be a valid yaml.  That's is the ONLY requirement

-------------------------------
# substitute or evaluate MACRO expressions in YAML

- `asux.js yaml macro /tmp/props.txt --inputfile /tmp/input.yaml -o /tmp/out.yaml`
<br>(Apologies: For now, provide any junk value to `--yamlpath` for `macro` command also.  Need to improve code, so that, `--yamlpath` is required ONLY for all other commands)
     - All variable-expressions in `input.yaml` file should be `${ASUX::XYZABC}`<br>The `props.txt` file should have an entry like: `XYZABC=somethingsomething`<br>Any other expression WITHOUT the `ASUX::` PREFIX are left untouched
     - EXAMPLE contents of `/tmp/props.txt` and  `/tmp/input.yaml` are below.

```
## Java Properties file props.txt.  The format is: Key=Value
Key101=SHORTVALUE101
Key202=LOOOOOOOOOONG VALUE 202
```

```
# YAML file: input.yaml
swagger: '${version}'   ## Note this line will Not be affected by the macro.  There is NO ASUX:: prefix
paths:
  /${URL}:         ## Note this line ALSO will Not be affected by the macro.  There is NO ASUX:: prefix
    put:
      responses:
        ${ASUX::Key202}:
          description: ${ASUX::Key101}

```

-------------------------------
# Run a BATCH of YAML commands

`node asux.js yaml batch mySampleBatch.txt -i my-petstore.yaml -o -`

```
### This is the file 'mySampleBatch.txt'
set batch-lookup-properties-file=myProperties.txt
# Note: this properties-file will have 100+ rows.. like:
#             us-east-1a=ASXPLACEHLDR-subnet-1
#             us-east-2a=ASXPLACEHLDR-subnet-2
# batch-lookup-properties-file could have been a cmdline param, but it’s MUCH MORE useful to load multiple props files in a single batch!

// this is also a comment!
// Both '#' and '//' an appear ANYWHERE ( even at the end of a command).  Convenient for documentation!

-- Also, this a comment, but no character can precede the hyphen, not even WHITESPACE.
-- As in, the double-dash comment line should have the '--' at the very 1st character of the line.
-- NO INDENTATIONS ALLOWED .. only for '--'.     This restriction does NOT apply to '#' and '//'

# Note: In the following we have missing -i & -o .  cmd-line options!
#       It means that - by default - stdin/stdout respectively.
# The output of a line is the input for the SUCCESSOR line
# Well! The input for the 1st command in this BATCH is given by the -i cmdline-option to the yaml batch command!
# And.. the output of the LAST command in this BATCH is sent to what's specified in the -o cmdline-option to the yaml batch command!

# NOTE for the aws.cli commands to work, you MUST provide accurate values for --region & --profile
###### aws.sdk list-regions ## This is Not of much use.
aws.sdk describe-availability-zones -region XYZ -profile XYZ
yaml fromJSON   ## This will take the JSON output by the above aws.sdk and convert it into YAML.
yaml read availability.[].ZoneName   ## Take the YAML and give me a simple list of AZs, in plain text, one per line

saveAs @filename ##### Warning! Will NOT overwrite any Existing file!

saveAs tempName #### Note: Not as a file!  It is used EXCLUSIVELY within this BATCH file
# You may never need to use ‘saveAs’ as you are required to provide ‘-o’ option for entire Batch command
# .. but.. if you need multiple DERIVED-inputs within a single batch-script.. yeah! we have saveAs!

// useAsInput @filename ### At a random spot within a batch script.. you can switch your input (equivalent to switching -i)
// useAsInput tempName  ### same as above, but MUST be a 'saveAs' from within this same batch-file

//--------------------------------------------------
foreachline    ### Yeah! Loops!  
   # foreachline can handle both a simple text output (from previous line) as well as very simple KV-pair YAML
   # 2 predefined variables are available within the body of foreachline:-
   #   They are:  ${ASUX::linenum}       and     ${ASUX::line} 
   #
   # Works best for plain text.  If YAML is output from above command, then ${ASUX::line} refers to JUST iterates thru the KEYs in the YAML file.

saveProperty  @fileName 'MyPublic-Subnet-${ASUX::linenum}' ${ASUX::line} 
saveProperty  tempName 'MyPublic-Subnet-${ASUX::linenum}' ${ASUX::line} ### why saveProperty - vs. - replace command? What if ASUX:: variable in RHS!?  What if ASUX:: variable is PART of a key!

yaml replace  ${ASUX::line} ${ASUX::LOOKUP::line} 
## note : batch-cmd - when it detects ASUX::LOOKUP .. it will will first check if -i was a simple KV-pair YAML, and use ${ASUX::line} as key and lookup for value. If none found, next lookup in batch-lookkp-properties-file. 

end            ### End of foreachline loop
//--------------------------------------------------

useAsInput tempName   // see 'saveAs tempName' above.

yaml macro @<properties-file>
yaml delete **.ASUXPLACEHOLDER*
## above delete MUST exactly FOLLOW the MACRO-command, in this specific way.. .. to get rid of subnet-4 and subnet-5 yaml-SUBtrees, for regions with just 3 subnets. Make sure, in yaml-file, you have ASUXPLACEHOLDER-subnet-3/4 
```

----------------------------------------------------

[EoPg]
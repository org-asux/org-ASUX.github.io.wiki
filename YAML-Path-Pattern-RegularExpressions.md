# YAML Paths a.k.a.  YAML Path-patterns a.k.a. YAML-Path Regular-Expressions

A YAML Path (also referred to as: YAML Path-Pattern) is composed of a SEQUENCE of "Path-<b>ELEMENT</b> Patterns" separated by "delimiter" (like period/dot/".")<br>
Each <b>ELEMENT</b> is a full-fledged <b>Regular Expression</b> pattern.

A must-read reference for <b>Regular Expressions</b> (a.k.a. <b>RegEx</b> or <b>RegExp</b>) as supported by org.ASUX (is exactly what is supported by Java) = [https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html#sum](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html#sum)

All of the following assume delimiter is a COMMA.<br>
You can choose any other delimiter (by providing a `--delimiter "|"` to the cmdline)

- To state the obvious, make it a habit that the YAML-Path pattern/RegExp is between SINGLE quotes (`'`).<br>Try to avoid double-quote-character (`"`).
- <b>Your Question</b>: _in this page, I see a lot of text like:_ `paths -> /pet -> put -> responses -> 200`
<br>_What does it mean?_
<br><b>Answer</b>: It means the YAML looks like this.
```
   paths:
      /pet:
          put:
             X:
             Y:
             responses:
                 200:
```

# Examples

- `'paths.*.*.responses.200'`<br><b>ATTENTION: This is a human readable pattern, NOT a 100% proper RegExp-pattern</b>
<br>Internally, within this code, the above is converted into an array of RegExp as follows:
```
paths    .*      .*       responses      200
```
- `'paths,*,(get|put|post),responses,200'`
    - Will match any of the following
    - Example: `paths -> /pet -> put -> responses -> 200`
    - Example: `paths -> /pets -> get -> responses -> 200`
    - Example: `paths -> /users -> post -> responses -> 200`
- `paths,/pet,put,**,type`
    - this will match `paths -> /pet -> put -> (.. as many parent-child YAML elements as feasible .. ) -> type` where 'type' is a key/lhs (example of 'type' being a key/lhs is: `type: Integer`)
    - Example: `paths -> /pet -> put -> ??? -> type`
    - Example: `paths -> /pet -> put -> ??? -> ??? -> type`
    - Example: `paths -> /pet -> put -> ??? -> ??? -> ??? -> type`
    - Example: `paths -> /pet -> put -> ??? -> ??? -> ??? -> ??? -> type`
    - .. you get the point :-)
- `'paths,/pet,put,*,*,type'`
    - SIMILAR to the above.. but limited to EXACTLY 2 unknowns'???' only: `paths -> /pet -> put -> ??? -> ??? -> type`
- `'paths,/pet,put,parameters,2,type'`
    - There are 2 scenarios this RegExp pattern will work:
        - Scenario 1: You have a key/lhs whose value is exactly == '2'<br>Example:<br>`2: YAML standard allows numbers on LHS of a colon.`
        - Scenario 2: The 'parameters' YAML-element MUST be an array and '2'' will ONLY MATCH the 2nd Array element
```
   paths:
      /pet:
          put:
             parameters:
             - type: This will NOT NOT NOT NOT NOT NOT be matched by the above RegExp
               name: XYZ.  Nope. This will NOT match.
             - type: This will MATCH.  ## <<<-----------------------
               name: ABC - but THIS WILL NOT NOT NOT NOT match
             - type: This will NOT NOT NOT match
```
- `paths,/pet,put,parameters,[13],type'`
    - SIMILAR to the above.. but .. <b>instead of #2</b> it will match '1st' and '3rd' array elements of the 'parameters' YAML-element
- `paths./pet*.(get|put|post).responses.200`.<br>ATTENTION: Each element in the above is 100% proper RegExp-pattern.
- `paths.*.(get|put|post).responses.200`<br><b>ATTENTION: Because of the star/asterisk/<code><b>"*"</b></code>, this is 99% proper RegExp-pattern :-)
<br>Notice the regexpr-difference versus the line above.</b>
<br>Internally, within this code, the above is converted into an array of RegExp as follows:
```
paths    .*      (get|put|post)       responses      200
```
- `'*,**,schema'`
   - Please do Not go crazy with RegExp.  This is identical to a simpler `'**,schema'`!

## Here are rules & exceptions(in a good way!) for YAML-Path Pattern

- Except for the 2nd rule (below) all RegExp symbols(like <b>`'+'`</b> or <b>`"[{]}`</b> as defined & supported by `java.util.regex` per [https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html#sum](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html#sum)) will work .. .. guaranteed by design!
- <b>Important - there is ONLY 1 deviation/substitution</b>: Whenever a star/asterisk/<b>`'*'`</b> with a delimiter on either side (that is, the Path-ELEMENT is EXACTLY = star/asterisk/<b>`'*'`</b>).. .. is detected, it is <b>automatically</b> replaced with <b>`".*"`</b> <br/>This substitution is only for human convenience.</li>
- Any other use of RegExp compatible star/asterisk/<b>`'*'`</b> (example: `paths./pet*.{get|put|post}.responses.200`) will be used as is - to match YAML elements.
- Note: <b>`**`</b> (<b>double</b> star/asterisk/<b>`'*'`</b>) implies unlimited-match prefix.  It's a Special case: `"**"` represents a deviation of `java.util.regexp` specs on what qualifies as a regular-expression.  This deviation is a very human-friendly easy-2-understand need.


[EoPg]
Each problem is defined by a textproto file in the `problems` subdirectory of the data directory. A minimal debugging problem definition looks like:

```
id: 1
title: "Echo"
description_text: "Python program to echo the first input line"
order_index: 1
color: '#ccaabb'

debugging_problem: {
    language: "python3"
    precode: "# Uses the print and input functions"
    code: "print(input)"
    postcode: ""
    answer: "print(input())"
}
```

## General Fields:

 - `id`: int32 uniquely identifying this problem 
 - `title`: string
 - `description`: defined by including one of the following:
   - `description_text`: inline HTML.
   - `description_file`: path to an HTML file containing the description, resolved relative to the problems directory.
 - `order_index`: int32 used to sort problems in a specific order
 - `color`: string hex used to accent. For competitions with balloons, this would ideally match the problem's balloon color.

## Specific Fields:
 - `value`: defined by including one of the following:

### Debugging
   - `debugging_problem`: message containing debugging-specific data.
     - `language`: string describing the programming language used. Only used for aesthetic purposes.
     - `precode`: string of uneditable code before the editable section
     - `code`: string of editable code
     - `postcode`: string of uneditable code after the editable section
     - `answer`: string of what `code` should look like after edits to be considered correct
     - `definition_file`: string path to a code file. If this is set, then the chunks inside will override `precode`/`code`/`postcode`/`answer` as shown below. Use line comments with no indentation to define a chunk. Line comments with indentation behavior is undefined.

```
# @DBG:PRECODE
def fizzbuzz():
    n = int(input())
    mul3 = n % 3 == 0
    mul5 = n % 5 == 0
# @DBG:CODE
    if mul3:
        return 'Fizz'
    if mul5:
        return 'Buzz'
    if mul3 and mul5:
        return 'FizzBuzz'
# @DBG:ANSWER
    if mul3 and mul5:
        return 'FizzBuzz'
    if mul3:
        return 'Fizz'
    if mul5:
        return 'Buzz'
# @DBG:POSTCODE
    return str(n)
```
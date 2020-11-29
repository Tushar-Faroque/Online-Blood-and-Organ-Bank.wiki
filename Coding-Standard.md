***

### Coding Standard For Python Language

***

🔷 **Indentation** 

Use 4 spaces per indentation level.
> Add 4 spaces (an extra level of indentation) to distinguish arguments from the rest.

<pre>def person(name, nid, phone, email):
    print(name)</pre>

<pre>if some_condition:
        do this
     else:
        do that</pre>

<br/>

🔷 **Maximum Line Length**

Limit all lines to a maximum of 79 characters. <br/>
> The Python standard library is conservative and requires limiting lines to 79 characters (and docstrings/comments to 72).

<br/>

🔷 **Imports**<br/>

Imports should usually be on separate lines. <br/>
Imports are always put at the top of the file, just after any module comments and docstrings, and before module globals and constants.

Imports should be grouped in the following order:
>1. Standard library imports.
>2. Related third party imports.
>3. Local application/library specific imports.<br/>

You should put a blank line between each group of imports.

✔️ **Correct:**
<pre>
import os
import sys
from subprocess import Popen, PIPE

import pandas as pd
import tensorflow as tf
</pre>

❌ **Wrong:**
<pre>
import sys, os
</pre>

<br/>

🔷 **String Quotes**<br/>

In Python, single-quoted strings and double-quoted strings are the same. 
> Pick a rule and stick to it.<br/> 
> When a string contains single or double quote characters, however, use the other one to avoid backslashes in the string.
> It improves readability.<br/>

<br/>

🔷 **Comments**<br/>

**Block Comments:**
> Block comments generally apply to some (or all) code that follows them and are indented to the same level as that code.
>> Each line of a block comment starts with a # and a single space (unless it is indented text inside the comment).<br/>
<pre>
# Compensate for border. These comments
# often cover multiple lines.
x = x + 1
</pre>


**Inline Comments:**
> An inline comment is a comment on the same line as a statement.
>> Inline comments should be separated by at least two spaces from the statement. They should start with a # and a single space.
<pre>
x = x + 1                 # Compensate for border
</pre>

<br/>

🔷 **Naming Conventions**<br/>

**Class Names:**<br/>
Class names should normally use the Pascal Casing convention.
<pre>
class DonateBlood:
      ...........

class Person:
      ......
</pre>

<br/>

**Variable Names:**<br/>
Use a lowercase single letter, word, or words. Separate words with underscores to improve readability.
<pre>
x = 1, 
course_name = 'CSE327',
id = 10214011
</pre>

<br/>

**Constants Name:**<br/>
Use an uppercase single letter, word, or words. Separate words with underscores to improve readability.
<pre>
PI = 3.1416,
TOTAL_NUMBER = 100
</pre>

<br/>

**Methods Name:**<br/>
Use a lowercase word or words. Separate words with underscores to improve readability.
<pre>
def print_something():
    print('Hello World!')
</pre>

<br/>

**Module Name:**<br/>
Use a short, lowercase word or words. Separate words with underscores to improve readability.
<pre>
main.py
settings.py
</pre>
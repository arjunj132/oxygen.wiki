These are the default commands for Oxygen:

---

### Operations

To perform operations, you can add strings (only add) by just typing them raw:

```python
"1" + "2"
```

This outputs (`string`):

```
12
```

Same with numbers, except you can perform more adding, subtracting, dividing, multiplication, and modulos:

```python
1 + 2
2 - 1
2 * 3
4 / 2
10 % 3
```

It outputs them as `floats:
```
3.0
1.0
6.0
2.0
1.0
```

**Format**

`string`:
```
<string> + <string>
```

`num`:
```
<num> <operation> <num>
```

---

### Printing

Printing is a very basic and essential task. To print a `string`, you type:

```python
print "string"
```

To print a `num` you just type the number:

```python
1
```

**Format**

`string`:
```
<keyword> <string>
```

`num`:
```
<num>
```


---



### Pass nothing

To do nothing, just type:

```
nothing
```

---

### Single Line Comments

A string (`"<text>"`) without any other purpose is ignored in Oxygen, so you can use a string as a single-line comment. Note it won't work when there are link breaks inside the comments.

---



### Functions

Functions pieces of code that are under a certain name. You can call the name and the code runs. Functions are used for making things more simple. You run a function like this:

```javascript
function name: print "code":
```

This defines a function under the name of `name`, that runs the code `print "code"`, and we signal that we are done by typing `:`

Now, we can run the function `name` by running:

```
name
```
The output should be `code`. Note that this won't work with the CLI.

**Format**

```
<keyword> <funcname>: <fundef>
<functioncalled>
```

---

### Using Imports

Imports are what give Oxygen extra features. They are packages the work as an extra part of Oxygen. They are created using Python. To import a package, we use the `OPL`, or the `Oxygen Package Library`.

To import a package, we use the `import` command:

```python
import "oplinfo"
```

In this case, we are importing the package `oplinfo`. You can find documentation about the auto-installed packages in our GitHub's `wiki` section.

After that, we can run the module's commands by typing a keyword followed by `()`:

```python
info()
```

Sometimes, a module requires some arguments. You add them inside the parentheses `()` (no spaces). For example:

```python
command("hello","args",1,123456789, ...)
```

An argument can be a `string` or `num`.

Imports can add more functionality to Oxygen's default commands.


---

### Creating Packages

To create a package, open the `opl` folder. Create a new folder with the name of the package.

Add a file called `commands.json` and add a file named `run.py`


```
opl:
    ...
    packagename:
        commands.json
        run.py
```

In `run.py`, add functions and stuff.
```python
def hello(name):
    print("hello, " + name)
```

In `commands.json`, add the definitions followed by `()` in a list.

```json
[
    "hello()"
]
```

Now your package is finished and you can call it:

```python
import "packagename"
hello("you are cool!")
```

---

### Spaces in packages

A space (` `), by Unicode `\u0020` is a short distance to separate 2 things, like commands. In packages, the character is not recognized. For example, this code will error:

```python
import "python"

python("""print("hello world")""")
```

But this code will succeed due to the `\u0020` being a code for ` `&nbsp;(space):

```python
import "python"

python("""print("hello\u0020world")""")
```

Note that one way to fix this is type the code in a text editor and replace all (<kbd>Ctrl</kbd> + <kbd>H</kbd>) ` `&nbsp;(space) with `\u0020`
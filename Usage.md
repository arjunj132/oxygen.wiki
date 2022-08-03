This is the defualt commands for Oxygen:

---

### Operations

Tho perform operations, you can add strings (only add) by just typing them raw:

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

It outputs them as `float`s:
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

Printing is a very basic and important task. To print a `string`, you type:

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



### Functions

Functions pieces of code that are under a certain name. You can call the name and the code runs. Functions are use for making things more simple. You run a function like this:

```javascript
function name: print "code":
```

This defines a function under the name of `name`, the run the code `print "code"`, and we signal that we are done by typing `:`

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

Imports are what gives Oxygen extra features. They are packages the work as a extra part of Oxygen. They are created using Python. To import a package, we use the `OPL`, or the `Oxygen Package Library`.

To import a package, we use the `import` command:

```python
import "oplinfo"
```

In this case, we are importing the package `oplinfo`. You can find documentation about the auto-installed packages in the `wiki` section of our GitHub.

After that, we can run the module's commands by typing a keyword followed by `()`:

```python
info()
```

Sometimes, a module requires some arguments. You add them inside the parentheses `()` (no spaces). For example:

```python
command("hello","args",1,123456789, ...)
```

A argument can be a `string` or `num`.

Imports can add more functionality to the Oxygen's defualt commands.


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

Now you package is finished and you can call it:

```python
import "packagename"
hello("you are cool!")
```

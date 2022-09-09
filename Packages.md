# `main`
This is a module developed for adding more commands, like math.

To understand more about how to use this, we need to understand `types`

In the `Default Commands` section, it talks about the 2 `types` in Oxygen: `string` and `number` (or `float`)

### Types

In the main module, it is different. These are some of the default python types:

**Type**|**Description**|**Convert**
:-----:|:-----:|:-----:
Any|Any of the types|N/A
None|Nothing|N/A
String|Arrays of bytes - for all Unicode characters - enclosed with " or '|str
Integer|A whole number|int
Float|A number with a decimal point|float
Complex|A complex number|complex
List|Similar to an array in JS- a list of values enclosed with brackets|list
Tuple|Similar to a list - enclosed with parenthesis - immutable|tuple
Dictionary|Python dictionary - enclosed with curly brackets - similar to JSON|dict

The convert section is used to convert values into other values. You will see these mentioned a lot.

There is also called returning. To use returning values, it needs to run inside another function

These are the functions in the `main` module:

## Import
First, add this at the beginning of your code:
```python
import "main"
```

## `oxygeninfo`
Provides information about Oxygen

```python
oxygeninfo()
```

```
Function info:
(function) oxygeninfo: () -> None

Parameters:
  None

Returns None
```

## `mainmoduleinfo`
Provides information about the `main` module

```python
mainmoduleinfo()
```

```
Function info:
(function) mainmoduleinfo: () -> None

Parameters:
  None

Returns None
```

## `add`
This adds 2 values:

```python
add(1,1)
```

```
Function info:
(function) add: (num1: Any, num2: Any) -> Any

Parameters:
  1. num1 - Any - first digit to add
  2. num2 - Any - second digit to add

Returns Any
```


## `subtract`
This subtacts 2 values:

```python
subtract(1,1)
```

```
Function info:
(function) subtract: (num1: Any, num2: Any) -> Any

Parameters:
  1. num1 - Any - first digit to subtract
  2. num2 - Any - second digit to subtract

Returns Any
```

## `multiply`
This multiplies 2 values:

```python
multiply(1,1)
```

```
Function info:
(function) multiply: (num1: Any, num2: Any) -> Any

Parameters:
  1. num1 - Any - first digit to multiply
  2. num2 - Any - second digit to multiply

Returns Any
```

## `divide`
This divides 2 values:

```python
divide(1,1)
```

```
Function info:
(function) divide: (num1: Any, num2: Any) -> Any

Parameters:
  1. num1 - Any - first digit to divide
  2. num2 - Any - second digit to divide

Returns Any
```

## `modulo`
This finds the remainder 2 values when running a division:

```python
modulo(1,1)
```

```
Function info:
(function) modulo: (num1: Any, num2: Any) -> Any

Parameters:
  1. num1 - Any - first digit to modulo
  2. num2 - Any - second digit to modulo

Returns Any
```

## `power`
This finds the power of the base and exponent:

```python
power(1,1)
```

```
Function info:
(function) power: (base: Any, exponent: Any) -> Any

Parameters:
  1. base - Any - base
  2. exponent - Any - exponent

Returns Any
```

## `pyprint`
Prints any value.

```python
pyprint("hello world")
```

1 parameter - Any

## `newline`
Prints a blank line

```python
newline()
```

Alternative can also be:

```python
print ""
```
or
```python
pyprint("")
```

## `convert`
Converts a type to another type.

For example, if I want to add one to two:

```python
pyprint(add(1,2))
```

But if 2 was a string, it would fail. So we need to convert `"2"` to `2` like this:

```python
pyprint(add(1,convert(int,2)))
```
To get 3. So what we did is this:

```
convert(int,2)
```

The 1st parameter is the `type`'s converter function (chack table and look for "convert" value), and the second parameter is the thing to convert



# `oplinfo`
This is a package that tells information about Oxygen.

First, import the library to your code:

```python
import "oplinfo"
```

Then ask for info:

```python
info()
```

# `python`
This is a crucial module. It runs python code inside of Oxygen.

To run the code:

```python
import "python"
python("""code goes here""")
```

Note that if your code has spaces, you will receive an error. To fix that, you should use use a text editor and use <kbd>Ctrl/Cmd</kbd> + <kbd>H</kbd> and replace spaces with `\u0020`

# `var`

Add variables in Oxygen. (no spaces)

Methods:

## `createvar`

Adds a variable to the database.

```python
createvar("var","value")
```

## `printvar`

Prints a variable's value

```python
printvar("var")
```

## `changevar`

Changes a variable's value

```python
changevar("var","value")
```

# `gui`

Starts a GUI based on Tcl/Tk. Supports most features in [`tkinter`](https://docs.python.org/3/library/tkinter.html) (no spaces - use `\u0020`)

Example:

```python
import "gui"

gui(label='text="hello"',geometry='300x300',title="TestApp")
```

Results in:

![Screenshot 2022-08-03 2 48 25 PM](https://user-images.githubusercontent.com/68869672/182686217-867a5308-fe4a-424b-9663-fdf6be97002b.png)


# `web`

Gives tools to create a web server.

## `server_start`

A method to start a web server. Requires a port number.

```python
start_server(8000)
```

## `server_quit`

A method to stop a web server started by using `server_start`. Requires a port number.

```python
start_quit(8000)
```

## `loadfile`

A method to add a file to the server by showing a popup. Requires a port number.

```python
start_server(8000)
```

# `time`

A few functions for dealing with time.

## `epoch_time`

Prints the Epoch Unix time.

Example:

```python
epoch_time()
```

The result:

```
1659649631.2562134
```

## `current_date`

Get the current date based on your local time. 

Example:

```python
current_date()
```

## `sleep`

Pauses the program for the specified amount of time in seconds.

```python
sleep(1)
``` 


# `pip`

The `pip` library is very useful for installing packages for use in the `python` library. It uses the built-in pip install to install packages.

To install, let's import pip and install "requests".

```python
import "pip"
installpip("requests")
```

We should get something like this:

```
Please use the `python` module to open and run the package
```

Now, for production uses we don't want the message so we can turn it off by using this code instead:

```python
import "pip"
installpipsilent("requests")
```

Now let's use the package. We can use the `python` module to use it.

```python
import "pip"
import "python"
installpipsilent("requests")
python("""import\u0020requests""")
python("""r\u0020=\u0020requests.get('https://httpbin.org/basic-auth/user/pass',\u0020auth=('user',\u0020'pass'))""")
python("""print(r.status_code)""")
```

Here it is hard to understand but technically in all of the python code I replaced space with `\u0020`.

We should get the `status_code`:

```
200
```
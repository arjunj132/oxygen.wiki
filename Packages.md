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
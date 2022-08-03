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

# `var`

Add variables in Oxygen.

Methods:

### `createvar`

Adds a variable to the database.

```python
createvar("var","value")
```

### `printvar`

Prints a variable's value

```python
printvar("var")
```

### `changevar`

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

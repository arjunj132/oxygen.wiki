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
# Install

```sh
$ go get https://jacebrowning/verchew
```

or

```sh
$ brew install verchew
```

# Configure

```yml
programs:
  - name: Python
    command: python --version
    output: Python 3.5.
  - name: R
    command: R --version
    output: R version 3.
```

# Run

```
$ verchew

Checking the version of Python:

$ python --version
Python 3.5.2

✔ MATCHED: Python 3.5.


Checking the version of R:

$ R --version
R version 2.5

✖ EXPECTED: R version 3.
```


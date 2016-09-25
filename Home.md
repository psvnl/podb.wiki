Welcome to the POdB wiki!

# What is POdB?

POdB is an application for managing purchase orders. It is targeted at small businesses that struggle to keep track of purchase orders generated, e.g., using Microsoft Word or Excel. POdB lets you create purchase orders as PDFs, and stores your purchase orders in a database. It also provides basic reporting functionality, e.g., a report showing all line items from a certain supplier over a certain period.

On a personal note, POdB is the application that I used to learn about PyQt, SQL Alchemy, and Reportlab.

Have a look at some screenshots [here](https://github.com/psvnl/podb/wiki/Screenshots), or jump straight into how it all works [here](https://github.com/psvnl/podb/wiki/How-it-works).

# Features

- Provides a standard form for filling in a purchase order
- Generates a PDF of a purchase order, complete with company logo and signature
- Stores purchase orders, supplier details, product details and project details in a database
- Supports SQLite and MySQL databases
- Configurable currency symbol, currency decimal places, tax name, tax rate and company logo

# Running POdB

POdB is written in Python. In addition to Python's standard libraries, POdB makes use of the following libraries:
- [PyQt](https://riverbankcomputing.com/software/pyqt/intro)
- [SQL Alchemy](http://www.sqlalchemy.org/)
- [Reportlab](http://www.reportlab.com/)

I used an [Anaconda](https://www.continuum.io/downloads) distribution, version 3.14.1, to develop POdB. It includes all of the required libraries.

## Running in a development environment

I use Eclipse and PyDev. To run in a development environment such as this, or from the command prompt, simply run the main.py module.

## Running from a distribution

I was able to build a single-folder distribution using [PyInstaller](http://www.pyinstaller.org/). However, this required a small change to the Reportlab library.

### Patch to Reportlab library

I had to make the following change to the `Anaconda3\Lib\site-packages\reportlab\lib\utils.py` module in order to get the PyInstaller build to work:

Change the return statement of function rl_isdir on line 690 from:

```python
return len(list(filter(lambda x,pn=pn: x.startswith(pn),list(__loader__._files.keys()))))>0
```

to:

```python
try:
     return len(list(filter(lambda x,pn=pn: x.startswith(pn),list(__loader__._files.keys()))))>0
except AttributeError:
     return False
```

This modification is described [here](http://stackoverflow.com/questions/35691320/issues-with-pyinstaller-and-reportlab).

### Creating the distribution

Once the patch has been applied to the Reportlab library, creating the distribution is as easy as running the following command at the command prompt in the folder where your code is:

`pyinstaller POdB.spec`

Note that the committed spec file has the code at `C:\Projects\podb`. You should change this to match the path to your code, or create your own spec file as per the Pyinstaller documentation.

The PyInstaller spec file is committed with the code (POdB.spec). Therefore, creating the single folder distribution is as easy as running the following command 

### Running the code

PyInstaller will create a folder called `dist`, inside of which will be a folder called `POdB`. Here you will find the executable to run - `POdB.exe`.
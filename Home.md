# POdB

Welcome to the POdB wiki!

## What is POdB?

POdB is an application for managing purchase orders. It is targeted at small businesses that struggle to keep track of purchase orders generated, e.g., using Microsoft Word or Excel. POdB lets you create purchase orders as PDFs, and stores your purchase orders in a database. It also provides basic reporting functionality, e.g., a report showing all line items from a certain supplier over a certain period.

On a personal note, POdB is the application that I used to learn about PyQt, SQL Alchemy, and Reportlab.

Have a look at some [[https://github.com/psvnl/podb/wiki/Screenshots][screenshots]].

## Features

- Provides a standard form for filling in a purchase order
- Generates a PDF of a purchase order, complete with company logo and signature
- Stores purchase orders, supplier details, product details and project details in a database
- Supports SQLite and MySQL databases
- Configurable currency symbol, currency decimal places, tax name, tax rate and company logo

## Running POdB

POdB is written in Python. In addition to Python's standard libraries, POdB makes use of the following libraries:
- [PyQt](https://riverbankcomputing.com/software/pyqt/intro)
- [SQL Alchemy](http://www.sqlalchemy.org/)
- [Reportlab](http://www.reportlab.com/)

I used an [Anaconda](https://www.continuum.io/downloads) distribution, version 3.14.1, to develop POdB. It includes all of the required libraries.

### Running in a development environment

I use Eclipse and PyDev. To run in a development environment such as this, or from the command prompt, simply run the main.py module.

### Running from a distribution

I was able to build a single-folder distribution using [PyInstaller](http://www.pyinstaller.org/).
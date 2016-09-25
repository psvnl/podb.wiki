# Create a purchase order in the main window

In the main window you can create a new purchase order (PO) or open an existing one. 
* The PO is automatically assigned a unique order number, using a prefix that has been previously configured. 
* The PO is associated with a certain project. Projects are set up in a separate dialog, as shown below. 
* A supplier is chosen from a combo box. Suppliers are set up in a separate dialog, as shown below.
* Parts supplied by the selected supplier may then be chosen in the "Products" section of the main window. The products supplied by a certain supplier are set up in a separate dialog, as shown below.
* Other fields are edited as required: product price, discount and quantity; payment terms; the delivery date, address and GPS coordinates; additional notes.
* Once you're done, you click the save button. The PO may be exported to PDF as shown below.

[[https://github.com/psvnl/podb/blob/master/screenshots/mainwindow.jpg]]

# Set up projects

The projects dialog allows you to define a number of projects that may be referenced in you POs. A project has a code and a description. You can later use the project code to filter data when you produce reports.

[[https://github.com/psvnl/podb/blob/master/screenshots/projectsdialog.jpg]]

# Set up suppliers

The suppliers dialog allows you to set up the details of your suppliers.

[[https://github.com/psvnl/podb/blob/master/screenshots/suppliersdialog.jpg]]

# Set up products per supplier

The products dialog allows you to set up the details of the products supplied by a certain supplier. Although a "Current Price" and "Current Discount" are defined in the products table, and are used to initialise the price and discount in the main window when a product is added to the PO, the price and discount may be overwritten in the main window. In other words, they are stored with the PO.

[[https://github.com/psvnl/podb/blob/master/screenshots/productsdialog.jpg]]

# Generate the purchase order as a PDF

A standard format is used for the PO PDF. When you configure the POdB application using the configuration wizard (see below), you specify your company's name, contact details, PO signatory, a company logo picture file for the top left corner (optional), and a signature picture file (optional). 

[[https://github.com/psvnl/podb/blob/master/screenshots/samplereport.jpg]]

# Configure the application using a wizard

The database is configured using the configuration wizard. The POdB application allows you to choose either a MySQL database or a SQLite database. When using a SQLite database, only the database filename needs to be specified. When using a MySQL database, additional parameters are required to connect to the (remote) database. Once the connection to the database has been successfully tested, you can proceed to the next page of the wizard.

[[https://github.com/psvnl/podb/blob/master/screenshots/configwizardp1.jpg]]

You specify permanent settings in the second page of the wizard.

[[https://github.com/psvnl/podb/blob/master/screenshots/configwizardp2.jpg]]

You specify company details in the third page of the wizard. These settings may be changed later.

[[https://github.com/psvnl/podb/blob/master/screenshots/configwizardp3.jpg]]

In the final page of the wizard, the default payment terms and PO status can be defined. Also, the tax rate is specified.
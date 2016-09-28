# Module overview

[Table 1](#table-1) groups the modules of the POdB application into functional groups. These groups are discussed in the sections below.

#### Table 1
| Group | Description | Modules |
| ----- | ----------- | ------- |
| [Configuration](#configuration-modules) | These modules manage the configuration of the POdB application, i.e., application settings. | [```appconfig.py```](https://github.com/psvnl/podb/blob/master/appconfig.py)<br/>[```userconfigmodel.py```](https://github.com/psvnl/podb/blob/master/userconfigmodel.py) |
| [Database structure](#database-structure-modules) | These modules define the structure of the database tables and the relationships between them. | [```product.py```](https://github.com/psvnl/podb/blob/master/product.py)<br/>[```project.py```](https://github.com/psvnl/podb/blob/master/project.py)<br/>[```purchaseorder.py```](https://github.com/psvnl/podb/blob/master/purchaseorder.py)<br/>[```purchaseorderproduct.py```](https://github.com/psvnl/podb/blob/master/purchaseorderproduct.py)<br/>[```supplier.py```](https://github.com/psvnl/podb/blob/master/supplier.py)<br/>[```userconfig.py```](https://github.com/psvnl/podb/blob/master/userconfig.py)<br/> |
| [Main window](#main-window-modules) | These modules implement the main window of the POdB application. | [```mainwindow.py```](https://github.com/psvnl/podb/blob/master/mainwindow.py)<br/>[```ui_mainwindow.py```](https://github.com/psvnl/podb/blob/master/ui_mainwindow.py)<br/> |
| [Dialogs](#dialogs-modules) | These modules implement the various dialogs of the POdB application. | [```productsdialog.py```](https://github.com/psvnl/podb/blob/master/productsdialog.py)<br/>[```projectsdialog.py```](https://github.com/psvnl/podb/blob/master/projectsdialog.py)<br/>[```purchaseordersdialog.py```](https://github.com/psvnl/podb/blob/master/purchaseordersdialog.py)<br/>[```reportsdialog.py```](https://github.com/psvnl/podb/blob/master/reportsdialog.py)<br/>[```suppliersdialog.py```](https://github.com/psvnl/podb/blob/master/suppliersdialog.py)<br/>[```ui_productsdialog.py```](https://github.com/psvnl/podb/blob/master/ui_productsdialog.py)<br/>[```ui_projectsdialog.py```](https://github.com/psvnl/podb/blob/master/ui_projectsdialog.py)<br/>[```ui_purchaseordersdialog.py```](https://github.com/psvnl/podb/blob/master/ui_purchaseordersdialog.py)<br/>[```ui_reportsdialog.py```](https://github.com/psvnl/podb/blob/master/ui_reportsdialog.py)<br/>[```ui_suppliersdialog.py```](https://github.com/psvnl/podb/blob/master/ui_suppliersdialog.py)<br/> |
| [Configuration wizard](#configuration-wizard-modules) | These modules implement the wizard that is used to configure the POdB application. | [```configwizard.py```](https://github.com/psvnl/podb/blob/master/configwizard.py)<br/>[```ui_configwizard.py```](https://github.com/psvnl/podb/blob/master/ui_configwizard.py)<br/>[```ui_configwizardp1.py```](https://github.com/psvnl/podb/blob/master/ui_configwizardp1.py)<br/>[```ui_configwizardp2.py```](https://github.com/psvnl/podb/blob/master/ui_configwizardp2.py)<br/>[```ui_configwizardp3.py```](https://github.com/psvnl/podb/blob/master/ui_configwizardp3.py)<br/>[```ui_configwizardp4.py```](https://github.com/psvnl/podb/blob/master/ui_configwizardp4.py)<br/>[```ui_configwizardp5.py```](https://github.com/psvnl/podb/blob/master/ui_configwizardp5.py)<br/> |
| [Data models](#data-models-modules) | These modules implement data models, typically derived from QAbstractTableModel, that access the database table data. | [```activepurchaseordermodel.py```](https://github.com/psvnl/podb/blob/master/activepurchaseordermodel.py)<br/>[```lineitemmodel.py```](https://github.com/psvnl/podb/blob/master/lineitemmodel.py)<br/>[```productmodel.py```](https://github.com/psvnl/podb/blob/master/productmodel.py)<br/>[```projectmodel.py```](https://github.com/psvnl/podb/blob/master/projectmodel.py)<br/>[```purchaseordermodel.py```](https://github.com/psvnl/podb/blob/master/purchaseordermodel.py)<br/>[```reportmodel.py```](https://github.com/psvnl/podb/blob/master/reportmodel.py)<br/>[```suppliermodel.py```](https://github.com/psvnl/podb/blob/master/suppliermodel.py)<br/> |
| [SQL Alchemy specific](#sql-alchemy-specific-modules) | These modules create the SQL Alchemy objects that are required for accessing the database. | [```sqlabase.py```](https://github.com/psvnl/podb/blob/master/sqlabase.py)<br/>[```sqlaengine.py```](https://github.com/psvnl/podb/blob/master/sqlaengine.py)<br/>[```sqlasession.py```](https://github.com/psvnl/podb/blob/master/sqlasession.py)<br/> |
| [PDF reports](#pdf-reports-modules) | This module implements all PDF reporting. | [```pdfreports.py```](https://github.com/psvnl/podb/blob/master/pdfreports.py)<br/> |
| [Other](#other-modules) | Miscellaneous modules. | [```main.py```](https://github.com/psvnl/podb/blob/master/main.py)<br/>[```conversions.py```](https://github.com/psvnl/podb/blob/master/conversions.py)<br/>[```customdelegates.py```](https://github.com/psvnl/podb/blob/master/customdelegates.py)<br/>[```datavalidation.py```](https://github.com/psvnl/podb/blob/master/datavalidation.py)<br/>[```dbaccess.py```](https://github.com/psvnl/podb/blob/master/dbaccess.py)<br/>[```dbfieldsizes.py```](https://github.com/psvnl/podb/blob/master/dbfieldsizes.py)<br/>[```messagebox.py```](https://github.com/psvnl/podb/blob/master/messagebox.py)<br/>[```resources_rc.py```](https://github.com/psvnl/podb/blob/master/resources_rc.py)<br/> |

# Configuration modules

## Application configuration

Application configuration refers to configuration settings that are expected never to change. Some examples of these settings are the company name, the database settings and the currency symbol. 

The application configuration settings are stored in a text file called ```settings.cfg```, which is created when the configuration wizard is run. The ```settings.cfg``` file structure is as follows:

```
[Database]
password = 
port = 
name = 
host = 
driver = 
type = sqlite
filename = my_purchase_orders.db
username = 

[Company]
name = My Company Inc.

[Purchase Order]
number_prefix = MCI

[Locale]
tax_name = VAT
currency_decimal_places = 2
currency_symbol = R
```

The application configuration is available to the application as global variables ```app_config``` and ```app_config_ok```. These variables are created by importing the [```appconfig.py```](https://github.com/psvnl/podb/blob/master/appconfig.py) module. The [```main.py```](https://github.com/psvnl/podb/blob/master/main.py) module does this once, and then passes the ```app_config``` variable to the initializer of the ```MainWindow``` class, which in turn passes it to the initializers of other classes as required.

## User configuration

User configuration refers to configuration settings that may change from time to time. Some examples of these settings are the company's physical address and the purchase order signatory's name. 

The user configuration settings are stored in the user_config table of the database, as illustrated in [Figure 1](#figure-1). The user configuration may be changed by running the configuration wizard. If the settings are changed then a new entry is created in the user_config table.

The user configuration is available to the application via the ```UserConfigReader``` class, which is defined in the [```userconfigmodel.py```](https://github.com/psvnl/podb/blob/master/userconfigmodel.py) module. A ```UserConfigReader``` object is instantiated when required.

# Database structure modules

The structure of the POdB database is illustrated in [Figure 1](#figure-1).

[[https://github.com/psvnl/podb/blob/master/doc/podb_tables.png]]
##### Figure 1

## Notes on the database structure

1. Figure 1 indicates the modules in which the tables are defined, i.e.:

   * [```purchaseorder.py```](https://github.com/psvnl/podb/blob/master/purchaseorder.py)
   * [```project.py```](https://github.com/psvnl/podb/blob/master/project.py)
   * [```purchaseorderproduct.py```](https://github.com/psvnl/podb/blob/master/purchaseorderproduct.py)
   * [```product.py```](https://github.com/psvnl/podb/blob/master/product.py)
   * [```supplier.py```](https://github.com/psvnl/podb/blob/master/supplier.py)
   * [```userconfig.py```](https://github.com/psvnl/podb/blob/master/userconfig.py)

2. The types of the table fields in Figure 1 are SQL Alchemy types and not the underlying database's types. Refer to the SQL Alchemy documentation to understand what database type SQL Alchemy will choose to use.

3. All monetary values are represented as integers. The values are divided by a factor corresponding to the configured currency decimal places when they are read from the database. The values are multiplied by this factor when they are written to the database.

4. All percentages, e.g., total_tax or discount, are represented as integers. The values are divided by 100 when they are read from the database. The values are multiplied by 100 when they are written to the database.

5. The product table contains current_price and current_discount. These may be updated without affecting existing purchase orders because a purchase order's line item price and discount are stored in the purchase_order_product table.

6. Each purchase order (row in the purchase_order table) references an entry in the user_config table. This allows data like the company address, telephone numbers, logos, tax rate, etc., to be changed without affecting existing purchase orders.

# Main window modules

# Dialogs modules

# Configuration wizard modules

# Data models modules

# SQL Alchemy specific modules

# PDF reports modules

# Other modules
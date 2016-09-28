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
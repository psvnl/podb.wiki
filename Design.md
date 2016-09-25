# Configuration

## Application configuration

Application configuration refers to configuration settings that are expected never to change. 

The settings are stored in a text file called settings.cfg, which is created when the configuration wizard is run. The settings.cfg file structure is as follows:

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

## User configuration

# Database structure

The structure of the POdB database is illustrated in Figure 1.

[[https://github.com/psvnl/podb/blob/master/doc/podb_tables.png]]
**Figure 1**

## Notes on the database structure

1. Figure 1 indicates the modules in which the tables are defined, i.e.:

   * [purchaseorder.py](https://github.com/psvnl/podb/blob/master/purchaseorder.py)
   * [project.py](https://github.com/psvnl/podb/blob/master/project.py)
   * [purchaseorderproduct.py](https://github.com/psvnl/podb/blob/master/purchaseorderproduct.py)
   * [product.py](https://github.com/psvnl/podb/blob/master/product.py)
   * [supplier.py](https://github.com/psvnl/podb/blob/master/supplier.py)
   * [userconfig.py](https://github.com/psvnl/podb/blob/master/userconfig.py)

2. The types of the table fields in Figure 1 are SQL Alchemy types and not the underlying database's types. Refer to the SQL Alchemy documentation to understand what database type SQL Alchemy will choose to use.

3. All monetary values are represented as integers. The values are divided by a factor corresponding to the configured currency decimal places when they are read from the database. The values are multiplied by this factor when they are written to the database.

4. All percentages, e.g., total_tax or discount, are represented as integers. The values are divided by 100 when they are read from the database. The values are multiplied by 100 when they are written to the database.

5. The product table contains current_price and current_discount. These may be updated without affecting existing purchase orders because a purchase order's line item price and discount are stored in the purchase_order_product table.

6. Each purchase order (row in the purchase_order table) references an entry in the user_config table. This allows data like the company address, telephone numbers, logos, tax rate, etc., to be changed without affecting existing purchase orders.


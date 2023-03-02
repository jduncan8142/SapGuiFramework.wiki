# Introduction

SAPGUIFramework (SGF) is intended for use with BPTA (Business Process Testing Automation) available [here](https://github.com/jduncan8142/BPTA). Which there are strong ties to BPTA the usage of BPTA is not required and SGF can be used simply as any other python module and imported into your code. 

SGF is used for controlling the SAP GUI Windows desktop client application. SGF utilizes the native SAP GUI scripting engine for its interactions with the desktop client. The primary dependency is the pywin32 package from Mark Hammond without which SGF would not have been possible. 

Also note that if you don't already have Stefan Schnell's Scripting Tracker installed, please install it from his site [here](https://tracker.stschnell.de/) as it is extremely useful in identifying the SAP GUI client's element IDs. 

![Scripting Tracker Image](https://tracker.stschnell.de/tracker001.jpg)

***

# Installation
```
python -m pip install -e git+https://github.com/jduncan8142/SapGuiFramework.git
```

# Documentation
## Getting Started
### Imports
```
from Core.Framework import Session
```

### Initialize a new Session
```
s = Session()
```

### Open a new connection to the SAP GUI client
```
s.open_connection("<SAP Client Name from Login Pad>")
```

### Start a transaction
```
s.start_transaction("VA01")
```

### Entering text 
```
s.set_text(id="/app/con[0]/ses[0]/wnd[0]/usr/ctxtVBAK-AUART", text=<order_type>)
```

For the case of creating a sales order with transaction VA01 there is a helper function defined for your convenience for this and many other common tasks in SAP. You could use the above `s.set_text()` function 4 or move times but `s.fill_va01_initial_screen()` will make the task easier.

### Filling out the initial screen for VA01
```
s.fill_va01_initial_screen(s.case.Data['order_type'], s.case.Data['sales_org'], s.case.Data['dist_ch'], s.case.Data['division'])
``` 

### Filling the header data for VA01 
```
s.fill_va01_header(s.case.Data['sold_to'], s.case.Data['ship_to'])
```

### Filling line item data for VA01
```
s.fill_va01_line_items(s.case.Data['line_items'])
```

The line_items provided in the function variable must be a dictionary of key/value pairs field name and value. 

### Pressing Enter
```
s.enter()
```

### Saving
```
s.save()
```

Once saved in VA01 for example the newly created sales order is shown in the status bar. You can extract the value of that sales order using the function parse_document_number. 

```
new_sales_order = s.parse_document_number()
```


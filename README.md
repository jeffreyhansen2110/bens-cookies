# bens-cookies
This serves as a daily transaction manager (takes the daily menu, updates the dynamic inventory as transactions proceed, stores product prices, 
generates the charges due for each order via price * quantity) for Ben's Cookies

STEP-BY-STEP THROUGH THE CODE
1. Data comes from daily menus loaded as nested dictionaries - product name, product unit prices and product initial inventories (quantities)
2. Several blocks of code explore and print the menu for a given day (initially, it's Monday)
3. Next, two input statements take in put from the customer--a) what cookie? and b) how many?
4. An IF statement then checks the inventory for the requested cookie and, if inventory is less then amount requested, replies to the customer with a message indicating the current inventory
5. The customer is then asked if they want to change quantity requested or change the cookie requested
6. Subtract the quantity ordered from the inventory quantity for a given cookie
7. Calculates the total charge (i.e. quantity ordered * price)
8. Define a new function called customer order that takes a menu and incorporates steps 3 - 7 above
9. Creating a new menu for Tuesday (note that the products have changed)
10. Calling customer order function with the Tuesday menu, just to see the results.

# E-ecommerce-
practice manual testing project
Test Case ID	Module	Scenario	Type	Preconditions	Test Data	Steps	Expected Result	Actual Result	Status	Remarks
TC01	Product Details	Product page opens	Positive	User is logged in on saucedemo.com	standard_user / secret_sauce; Sauce Labs Backpack	"1. Open the inventory page
2. Click the product name"	Details page opens and the URL contains inventory-item.html?id=	Details page opens and the URL contains inventory-item.html?id=	pass	
TC02	Product Details	Correct details shown	Positive	User is logged in on saucedemo.com	standard_user / secret_sauce	"1. Note name, description, price on inventory page
2. Open the product
3. Compare"	Name, description, price and image match the inventory page	Name, description, price and image match the inventory page	pass	
TC03	Cart	Add to cart from details page	Positive	User is logged in on saucedemo.com	standard_user / secret_sauce	"1. Open a product
2. Click 'Add to cart'"	Button changes to 'Remove' and the cart badge shows 1	Button changes to 'Remove' and the cart badge shows 1	pass	
TC04	Cart	Remove from cart on details page	Positive	User is logged in; item already added to cart	standard_user / secret_sauce	"1. Open the product
2. Click 'Remove'"	Button changes back to 'Add to cart' and the cart badge disappears	Button changes back to 'Add to cart' and the cart badge disappears	pass	
TC05	Navigation	Back to products	Positive	User is logged in on saucedemo.com	standard_user / secret_sauce	"1. Open a product
2. Click 'Back to products'"	Inventory page opens	Inventory page opens	pass	
TC06	Cart	Item appears in cart	Positive	User is logged in on saucedemo.com	standard_user / secret_sauce	"1. Open a product and click 'Add to cart'
2. Click the cart icon"	Item shows in the cart with the correct name and price	Item shows in the cart with the correct name and price	pass	
TC07	Security	Access product page without login	Negative	User is not logged in	URL: saucedemo.com/inventory-item.html?id=4	1. Open the item URL directly in a new browser session	Redirected to login page with an error that you must log in first		fail	
TC08	Product Details	Invalid product ID	Negative	User is logged in on saucedemo.com	URL ?id=999	"1. Open a product
2. Change the id in the URL to 999
3. Press Enter"	Handled gracefully (error or 'Item not found'), no crash		fail	
TC09	Product Details	Non-numeric product ID	Negative	User is logged in on saucedemo.com	URL ?id=abc	"1. Open a product
2. Change the id in the URL to abc
3. Press Enter"	No broken page or server error		fail	
TC10	Security	Browser back after logout	Negative	User is logged in on saucedemo.com	standard_user / secret_sauce	"1. Open a product
2. Log out from the menu
3. Click the browser back button"	Product page is not accessible; user stays on the login page		fail	
TC11	Cart	Rapid clicking on 'Add to cart'	Negative	User is logged in on saucedemo.com	standard_user / secret_sauce	"1. Open a product
2. Click 'Add to cart' several times quickly"	Quantity stays at 1 and the badge shows 1			
TC12	Product Details	Product page as problem_user	Negative	User is on the login page	problem_user / secret_sauce	"1. Log in as problem_user
2. Open a product
3. Check image and buttons"	Correct image shown and buttons work (bugs expected here; log defects for failures)		
TC13verify the credentials 
<img width="2458" height="723" alt="image" src="https://github.com/user-attachments/assets/f7adab86-66d8-4754-ad62-a03b1ea0c9f7" />

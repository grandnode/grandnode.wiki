# GrandNode 3.90

## New default template fully based on Bootstrap 4

Theme is using Bootstrap 4 which offers exceptional shopping experience on every device. No more default GrandNode styles, template fully use only Bootstrap 4 what gives you possibility to easily create your own themes without problems and issues with compatibility with GrandNode. Theme creation never was so easy as with Bootstrap 4.0 Theme.
Accessibility is not the marketing babble. It's technical standard developed with individuals and organizations around the whole world. You may don't know but only in United States 57 millions of people (19%!) have disability issues. This number shows how important is to help them with website exploring. Current standard is Web Content Accessibility Guidelines (in shortcut WCAG) 2.0. Examples of Accessibility solutions? Text alternatives for non-text content such as sliders, product images, also consistent navigation. More information about WCAG 2.0 guidelines you can find on official W3 site here: http://www.w3.org/WAI/WCAG20/glance/

Store performance is the most important thing in e-commerce industry. We know it, so our template meets all requirements in accordance with the latest web standards. It has almost 100/100 performance and speed rate on site performance tools and optimizers. It has been successfully validate by W3C, Wave and the most popular web accessibility and performance tools. Future is here.

Mobile is the future of nowadays e-commerce, so all stores, websites, blogs need to be compatible with smart phones, tablets. Our theme was tested with all the most popular devices and browsers. What gives you guarantee that this theme will be fully compatible with them.

## Categories for newsletters

You are able to specify newsletter category. When customer will subscribe to the newsletter, he will be able to choose which category interests him, category A, B, C. Then you can export customers interested in specified categories and send them emails.

## Interactive forms
Totally new feature which gives you possibility to create custom forms which can appear when customer made specified action.

## Extended interface of shipping rate computation method
This new feature allows you to create new fields in shipping plugins. For example if developer wants to add in Shipping integration add field "Preferred hours of shipment" you can do it with this new feature.

## Watermark support

From the 3.90 version you are able to add watermark image or text to your pictures in the store. You can specify where watermark should appear, specify its position.

## Improved multi warehouse feature

In the newest version of GrandNode we've made some improvements. In the last versions when customer make an order GrandNode was calculating stock quantity from all available warehouses. From now you are able to select from which warehouse order should be send, if in used warehouse this product is out of stock, customer won't be able to order it.

## Application forces an update

From the 3.90 version when you are making an update only one thing which you need to do is open store and if application will check that you have old database - press "Run upgrade". It ease up process of upgrading, so even beginners are able to make this process fast and without any issues.

## Compliance with PCI DSS 3.2 Requirements

GrandNode Team puts the pressure on customers security. In the admin area appeared new settings.
**Password lifetime** - determine how long the password is active, after which time customer will be forced to change it.
**Maximum login failures** - determine after how many times failed attemps to login customer will be lockout.
**Lockout time (login failures)** - determine how long will customer be lockout.
**Unduplicated passwords number** - password must be unique. you can determine after how many password change you can duplicate it again.

## Rest of changes:
Default items in top menu (new settings)
Added new plugin Shipping Point
Possibility to set order minimum numer
Moved „Contact Us” emails to message templates
Voting for posts
Add pingo.exe to the project
New tax setting: „Default tax category for product”
Cache static content by default for 7 days (cacheControlMaxAge)
Stock quantity default value set to zero
Added a message token for custom customer attributes
Allow customer to apply multiple discount coupon codes
New library ImageProcessor
New type of condition: Unpaid orders in Customer Reminder
Changes in Event Publisher
Polls: ACL for polls, Limited to stores and languages for polls answers
Add new tokens: RecentlyViewedProducts.Products and RecentlyViewedProducts.ProductsWithPictures
Start end date to tier prices
Blog and news: New way for support multi language
Product reviews: Product can be reviewed only by customers who have already ordered it
Order: Hide the choice of payment method on checkout if „Use my reward points” is selected and points are enough to pay the order in full
Discount by vendor
Email sent to vendor should not be in the customer language
Improved campaign module: Added new conditions – customer role
SEO friendly URLs with Multiple Languages
Do not allow to remove required produts from the cart
Hide downloadable product tab if customer don’t have any
Payment method description
Customer reminders levels new option – add minutes
URL Referrer for Customer and Order
New activity type in Action Log – PublicStore. Viewed Url
Admin panel: Changes in the product edit
Admin panel: Allow editing of specification attribute on the product page
Admin panel: Blog and news list
Admin panel: Minor changes in import resources
New setting: Limit of featured products
New setting: Deactivating gift cards when deleting an order
Increase performance: Categories in top menu and category navigation block can use the same model
Increase performance: Optimalization for images
Increase performance: Save settings in panel administration
Increase performance: Orders
Increase performance: Changes in MongoDB indexes
Increase performance: Recently viewed products moved to database from cookies
Increase performance: Removed unused controllers
Increase performance: The speed of loading agents was increased and memory usage was reduced
Enable TLS 1.2 support for entire application

## Bug fixes:
Show images on wishlist
Counter for digital downloads
History of send emails in Mailing Campaigns
Vendors should not see product of other vendors in PDF Invoices
Action type „Login” shows log Customer: „null” in Action Log
Discount validation in order
Reminder level view
Appearance of levels in Customer Reminders history
Clear cache after delete manufacturer
Fixed problem with Picture Size (ValidatePicture)
Fixed problem with PayPal Direct
Fixed problem – GenericAttributes in customer action event
Fixed problem with Addres validation
Fixed problem with save checkout attributes
Fixed problem with Filtering by attributes
Fixed problem with deleted discounts
Fixed problem with deleted picture on the product
Fixed problem with Current Shopping cart after upgrade MongoDB library
Fixed Autofac warnings
Fixed Birthday Task in Customer Reminder
Minor text fixes

# GrandNode 3.80

## Highlight features and changes

**New design of admin panel** – totally new admin area, responsive, modern and fresh.
**Customer Reminder** – You will be able to set many automatic emails which will send to your customers after specified action. For example when customers often leave their shopping carts without purchase, you can make e-mails which will be send to all abandoned cart. (More on our blog)
**Customer Actions** – You can choose 5 different customer actions - for example - Add to cart, Add order, Viewed. Your next step is to determine which action conditions must be met to make specified reaction. Type of reactions in this feature:
**Banner** – Store automatically view banner which is assigned to a particular action.
**Email** – Store automatically send email to customer, who made particular action.
**Assign to customer role** – Store automatically assign customer to specified customer role.
**Assign to customer tag** – Store automatically assign customer to specified customer tag. (More on our blog)
**Add FluentScheduler to the project** – In GrandNode 3.80 you will be able to select time interval when Scheduled Task should run. You can select time interval (Every minutes, Every hours, Every days, Every weeks, Every months)
**Cumulative discounts** – In the process of creating discount you can select which discount should be cumulative and which shouldn’t be.
**New way to create IDs in store** – for the purposes of MongoDB we have to change way of creating IDs of products, customers, orders. Results are better performance and security of GrandNode
**Google Analytics integration on dashboards** – we’ve decided to implement many reports and statistics coming from Google Analytics. We know that it’s very important thing for every store owners. New reports available on dashboard (All traffic, Exit pages, Devices, Localization)
Now on dashboard you can also select a range of dates from which reports should be generated

## Improvements
Improved campaign module
Payment method limitation to Shipping Method
Shipping Method limitation to Customer Role
Payment method limitation to Customer Role
Sort product by bestsellers, most viewed products and on sale products
Free shipping in next purchase
Product reviews per store
Conditional checkout attributes
Add tags to customers
Advance search by vendors
Import/Export category and manufacturer from XLS/to XLS
“Ask question” on product card
ACL for checkout attributes, news
Units of products
Possibility to choose color of delivery date
Stats in product list
Improved Activity Log
Captcha 2.0
Product importing. Store owner can skip some product properties, which are not required
New product attributes – image squares
Store owner can change logo from admin panel
Browscap.org to detect search crawlers.
Improved customer profile – backend
Allow a store owner to specify whether a product is returnable or not
Changed functionality of returns – now customer can make the amount of refunds equal to the amount of the ordered products
Changed “in-store pickup” support
Allow store owner to set specified send time to campaigns (message templates)
Allow customers to edit wishlist items (same as in shopping cart)
Message Tokens for social network pages are added
Forums became responsive
Checkout attribute assigned to customer role with condition
Performance. Faster caching
Performance. Optimization of product importing process
Developers. Updated third ¬party libraries to the latest version.
Developers. Web API client support. Special user who handles requests from the Web API plugin
Developers. Preparation of testing system
 
# GrandNode 3.70 version
nopCommerce 3.70 adaptated to MongoDB database. 
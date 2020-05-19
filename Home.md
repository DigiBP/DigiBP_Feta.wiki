# Digitalisation of Business Processes - SS20

### TYPOGRAPHIC CONVENTIONS (TO-BE REMOVED ONCE THE WIKI IS COMPLETE)
- database/google sheet attributes, process task name, variables, etc. = ITALIC (add a underscore before/after the word)
- Use links to reference to other chapters (check the subprocess chapters to see how its done)
- Use lots of pictures (as our coach said, visualizations are preferred over long text passages). Upload the pictures to src/main/resources/images and check existing chapters to see how to add them to the wiki.

### Table of Contents
- [Introduction](1-Introduction/#introduction)
- [AS-IS Process](2-AS-IS/#as-is-process)
  - [Digitalisation Potentials](2-AS-IS/#digitalisation-potentials)
- [TO-BE Process](3-TO-BE/#to-be-process)
  - [Main Process](3-TO-BE/#main-process)
  - [Sub Processes](#sub-processes)
    - [Reserve Ingredients](#reserve-ingredients)
    - [Reorder Stock](#reorder-stock)
   - [Data Storage](#data-storage)
     - [Google Sheets](#google-sheets)
     - [Integromat Data Stores](#integromat-data-stores)
       - [Orders](#orders)
       - [Ingredient Stock](#ingredient-stock)
   - [Decision tables](#decision-tables)
     - [Order Validation](#order-validation)
     - [Determine if reorder required](#determine-if-reorder-required)
   - [Integromat Webhooks](#integromat-webhooks)
     - [Listening for new orders](#listening-for-new-orders)
     - [Get order details and send confirmation](#get-order-details-and-send-confirmation)
     - [Update issue list](#update-issue-list)
     - [Get Order Valid State](#get-order-valid-state)
     - [Add Order to Database](#add-order-to-database)
     - [Convert Order to Ingredient Quantities](#convert-order-to-ingredient-quantities)
     - [Reserve Ingredient Quantities in Stock](#reserve-ingredient-quantities-in-stock)
     - [Get Stock Levels](#get-stock-levels)
     - [Replenish Stock](#replenish-stock)
     - [Mark order as complete](#mark-order-as-complete)
   - [Chatbot](#chatbot)
- [Further Improvement Potentials](#further-improvement-potentials)

### Introduction

As we enter the digital era that is now commonly called the "4th Industrial Revolution", we see businesses, from the small to large-scale companies, changing their business processes to adapt. The World Economic Forum recognizes the "4th Industrial Revolution" as "a new era that builds and extends the impact of digitization in new and unanticipated ways." Companies are shifting from the "people-intensive process" that requires a high degree of human interaction and intervention towards a more "Integration-intensive process" where the focus is automating processes that integrate systems and applications. 

To a lot of businesses, SMEs and large enterprises, the digitalization of processes in the workflow system are becoming the path to survival in the fast and ever-changing digital environment. By following this path, companies aim to increase efficiency, speed, and accuracy in the work process. The digitalization of business processes also enables companies to gather data and use these data as leverage for business optimization and, possibly, new business models. 

Such is the case of this group's project on E-Retail for a small local bakery, which has recognized the potential for growth when it expanded its operations from selling baked goods from the store to catering private and corporate events. In this project, the group aims to show the company's journey to the digitalization of its business process to adapt to the ever-growing demands of the catering business.

User Story

As a Shop Assistant user      
When processing an order     
I want to be able to click on the Basket/Cart and verify the details of the order

As a Baker user 
When preparing an order 
I want to be able to check if the required ingredients are available so that I can raise a Purchase order for the missing ingredients

As a Shop Assistant user
When processing the payment
I want to be able to select the payment method and issue a receipt to the customer

### AS-IS Process

Here we see a picture of the to-be process:

![AS-IS Process](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/AS-IS.png "AS-IS Process")

First of all, the customer arrives in the bakery. The shop assistant greets the customer and asks for the order. The customer informs the shop assistant that he/she is looking to place an order for an event. The shop assistant takes the order by filling out a form. Once completed, it is checked the order with the customer to avoid any mistakes. The shop assistant informs the customer that the order will be ready in 3 days. Finally, the customer informs the shop assistant whether the order will be pick-up at the bakery, or shall be delivered to the customer address or desired premise. The payment terms are C.O.D - Cash on delivery.

Once the dialogue with the customer has ended, the shop assistant forwards the order to the baker. Latter checks the details of the order, and a check is performed to ensure enough ingredients are available. If there are enough ingredients on stock, the next step is to prepare the order for production 1 day before the scheduled pick-up or delivery date to keep the baked goods fresh. If there are not enough ingredients, the baker will then inform the logistics manager who is responsible for purchasing the raw materials for baking, as well as the packing and delivery of the baked goods. Once the raw ingredients have been purchased and the raw material inventory is replenished, the baker can proceed to bake the goods.

Once the goods are baked, the logistics manager will then prepare the goods for packing. He must first make a check if the items baked match those that were ordered by the customer by comparing the order form with the actual baked goods. If there are no discrepancies, he will proceed to pack the goods. If there is a discrepancy, he will inform the Baker. Once again, the Baker will check the following: if he has a finished product on the stock of the missing item from the order, or if he has enough ingredients to bake the missing item from the order. Once the missing item is fulfilled, the Logistics Manager will make one final check before packing. Once packed, the Logistics Manager will endorse the order to the Shop assistant if the arrangement is a pick-up, or, the Logistics Manager will deliver the goods if the arrangement is delivered on the customer's site. If it is a pick-up, the customer will arrive at the store and pays for the order. The shop assistant receives and processes the payment by preparing a Receipt and will then handover the order to the customer. After handing over the order to the customer, the shop assistant will update the order form by attaching a copy of the receipt and stamping on the form "Delivered".  If, however, the order is delivered on the customer's site, the Logistics Manager will receive and process the payment by preparing a Receipt upon delivery. Upon reaching the shop, the Logistics Manager will hand over the copy of the receipt and the order form to the shop assistant. The shop assistant will attach the receipt to the order form and stamp it delivered. 

#### Digitalisation Potentials

Here we can provide a short overview of discovered parts that can be digitalized

### TO-BE process

In the "To-be" process, the manual process for receiving the order will be replaced by an eShop, where the client can place their order by filling in a web form with the customer information such as name, address, contact number, as well as the order details: type pastry and quantity of order. When the order is submitted, the workflow engine receives the order which then registers the Order. This registration of the order triggers an order confirmation that will be sent to the client.  The order will go through a validation process where a decision rule will apply as to the minimum order quantity (MOQ) that will define the applicable lead time as per order quantity. If the order does not meet the MOQ,  communication will be sent to the client.  If the quantity is not adjusted, the order will be considered as void, thus, it will be deleted. Once the order is adjusted by the client to meet the MOQ, the order will proceed for preparation. 

In the order preparation process, the workflow engine will also determine whether the required ingredients are available to meet the desired order quantity. If the ingredients are not available, the system will trigger a Purchase order to be sent to the nominated supplier for the missing ingredient. If all ingredients are, however, available the process continues to Baking.

A raw material inventory check runs parallel to the task of validating the ingredients to determine the level of available raw material in stock. The consumption of the raw materials will be calculated in order to determine the reorder point for the raw materials. Once the inventory level of a raw material reaches the reorder point, a purchase order will be triggered to raise an order with the nominated supplier. In this way, the company is able to maintain an inventory stock level that will continue to support production.

Once the orders baked, the process will proceed to the checking step. This is a manual task that will be performed by the Logistics Manager as he will reconcile the items baked with the items ordered. If there is a discrepancy, the Logistics Manager will alert the Baker. If there's no discrepancy, the Logistics Manager will proceed to pack the order for delivery.  As stated in the "As-is" process, there are two delivery options: pick-up at the store or delivery to the customer's site. If the option is to deliver to the customer's site, the Logistics Manager will bring the order to the customer and process the payment on site. The payment option available is COD or Cash on delivery. But for an in-store pick-up option, the payment options available are Cash or by credit card. An official receipt will be issued at both delivery options to signify that the order is fulfilled and paid.

#### Main Process

description of main process.

##### Order Validation

show the dmn table here

#### Sub Processes

##### Reserve Ingredients

The subprocess to reserve the required ingredients to fulfil the order is displayed in the Figure below:

![Reserve Ingredients](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/SP-ReserveStock.png "Reserve Ingredients")

As input to the subprocess the order ID of the current order. The first task, _Convert Shopping Basket to Ingredients List_, uses this ID to retrive the required quantities of sandwiches, croissants, and pasteries from the Integromat data store. This is done with the Integromat Webhook call shown in [Convert Order to Ingredient Quantities](#convert-order-to-ingredient-quantities). The outputs, meaning the required quantities of the five ingredients, are used as input for second task, _Reserve Ingredients in Stock_. This task again triggers an Integromat Webhook call [Reserve Ingredient Quantities in Stock](#reserve-ingredient-quantities-in-stock), reducing the quantities in the Stock database ([Ingredient Stock](#ingredient-stock)). Once completed, the required ingredients have been removed from the stock and are reserved to fullfill the order, and the subprocess ends.

##### Reorder Stock

To prevent the stock from running low, every Thursday night a further subprocess is run, comparing the current stock levels with defined thresholds. If the levels of certain ingredients fall beneth the tresholds, a user task is triggered to reorder these. Once the stocks have been received, a webhook call updates the stock levels in the database and the subprocess ends. The process is visualized in the figure below: 

![Reorder Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/SP-ReorderStock.png "Reorder Stock")

Once the process is triggered based on the timer event, the first task, _Get Current Stock Levels_, uses an Integromat Webhook call ([Get Stock Levels](#get-stock-levels)) to retrieve all current stock levels of the five ingredients in the stock database. The outputs, meaning the five ingredient levels, are used as input for the second task, _Determine if reorder necessary_, which contains a decision table ([Determine if reorder required](#determine-if-reorder-required)). The output variable _reorderRequired_ from the decision table, specifies the next step within the subprocess. If no reorder is required, the subprocess ends. If a reorder is necessary, a user task is triggered, displaying a form with the ingredients and the required quantities to reorder. Once the user has ordered and received the ingredients, the task is marked as complete. In a last step, the task _Update Stock levels_, updates the stock database ([Ingredient Stock](#ingredient-stock)) by adding the new quantities which were reordered, via a Integromat Webhook ([Replenish Stock](#replenish-stock)). The inputs to this task are again the outputs from the decision table.

A further step towards digitalization would be to completely automate the stock reordering process. However, as this subprocess operates within a small local bakery, it is expected that ingredients are purchased locally from small companies or farms which are not fully digitalized. Therefore, the decision was made to keep this as user task.

#### Data storage

-brief description of the google sheet and the integromat data stores

##### Google Sheets

-brief description of the google sheet

##### Integromat Data stores

###### Orders

###### Ingredient Stock

The ingredient stock contains the current stock levels of all ingredients. The data store consists of one table with the following structure:

As proof-of-concept only five different ingredient types are used:

- Ham
- Butter
- Salt
- Sugar
- Flower

The image belows shows how the data store looks like once in operation:

![Ingredient Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-IngredientStock.PNG "Integromat - IngredientStock Data Store")

During the process no new entries are ever created to the data store. Instead the _quantityInStock_ attribute is continuously reduced whenever quantities are removed to fullfill an order ([Reserve Ingredients](#reserve-ingredients)), or enlargened whenever the stock is replenished ([Reorder Stock](#reorder-stock)).

#### Decision tables

##### Order Validation

##### Determine if reorder required

In order to determine whether a reorder is necessary a decision table was created. For each of the five ingredients (ham, butter, salt, sugar, flower) a threshold level was defined:

- Ham: 5000 g
- Butter: 10'000 g
- Salt: 8000 g
- Sugar: 9000 g
- Flower: 10000 g

A total of 32 rules were created, covering all possible situations in which between 0 and all five ingredients need to be reordered. An example of the first few rules are shown in the figure below:

![Determine if reorder required](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/SP-DMN-ReorderStock_1.PNG "Determine if reorder required")

The second figure shows possible outputs from the decision table. In every situation, a total of six variables are generated as output. The first one (Reorder?) determines if a reorder is necessary (used for the process flow within the subprocess [Reorder Stock](#reorder-stock). This is always true when it is necessary to reorder an ingredient. The other five variables are linked to the five ingredients, specificing whether the ingredient has to be reordered.

![Determine if reorder required](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/SP-DMN-ReorderStock_2.PNG "Determine if reorder required")

Importantly to mention hereby, is the fact that only five ingredients are managed within our stock database. Therefore, the number of rules in the decision table remains rather small. In a real-world situation however, a stock database can contain 100+ ingredients. As a result, the decision table would have to contain an extremely high number of rules. Usually in this situation an ERP / Rule-based system is used to automate this part. The decision table developed in this situation is therefore simply a proof of concept on how it could work, but is not really suitable for real-world scenarios.

#### Integromat Webhooks

##### Listening for new orders

##### Get order details and send confirmation

##### Update issue list

##### Get Order Valid state

##### Add Order to Database

##### Convert Order to Ingredient Quantities

Once the order has been added to the database and is ready to be fullfilled the first step is to calculate the amount of ingredients required. This is done by the following Integromat Scenario:

![Convert Order to Ingredient Quantities](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetIngredientQuantities.PNG "Get Ingredient Quantities - Integromat Scenario")

The ID of the specific order is required as input to the Webhook. An example is shown below using Postman:

![Convert Order to Ingredient Quantities](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetIngredientQuantities_Input.PNG "Get Ingredient Quantities - Integromat Scenario")

In a first step the quantities of sandwiches, croissants, and pasteries are retrieved from the order database (LINK TO DATABASE). Secondly, the ingredients list is retrieved from Google Sheets (GOOGLE SHEETS). There is no filter set, as all ingredients from the list must be considered. As output for the Webhook response, an array is created and converted to JSON. The array contains a list, containing two variables, for each ingredient type. The first variable (_ingredient_) determine the type of ingredient, and the second one (_quantitiy_) specifies the quantity required to fullfill the order. This quantitiy is calculated with the following formula:

- quantity per unit * quantity of the order

To avoid multiplying every ingredient with the quantity of sandwiches, croissants, and pasteries, _IF()_ statements were combined. For ingredients which apply to all products, the total sum is used as multiplier. The _IF()_ statements are visualized in the Figure below:

![Convert Order to Ingredient Quantities](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetIngredientQuantities_Array.PNG "Get Ingredient Quantities - Integromat Scenario")

An example of the Webhook response is demonstrated below using Postman:

![Convert Order to Ingredient Quantities](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetIngredientQuantities_Output.PNG "Get Ingredient Quantities - Integromat Scenario")

##### Reserve Ingredient Quantities in Stock

Once the required quantities of each ingredient to fullfill the order has been calculated by the Integromat Scenario [Convert Order to Ingredients Quantities](#convert-order-to-ingredient-quantities), the next step is to reserve these quantities from the stock to avoid conflicts. This is done by using the scenario depicted below:

![Reserve Ingredient Quantities from Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReserveIngredients.PNG "Reserve Ingredient Quantities - Integromat Scenario")

As input to the Webhook, coming from the subprocess [Reserve Ingredients](#reserve-ingredients), is a list with all quantities required. An example is shown below using Postman.

![Reserve Ingredient Quantities from Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReserveIngredients_Input.PNG "Reserve Ingredient Quantities - Input")

This list is used to subtract the quantities from the data store. Multiple _IF()_ statements were combined to make sure that the quantities are substracted from the corresponding ingredient level, and is shown in the Figure below. No ouput is generated in the webhook response as the subprocess ends after this step.

![Reserve Ingredient Quantities from Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReserveIngredients_Update.PNG "Reserve Ingredient Quantities - Data store update")

##### Get Stock Levels

In order to retrieve the current stock levels of the stock data store, the following scenario was created:

![Get Stock Levels](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetStockLevels.PNG "Get Stock Levels - Integromat Scenario")

No input is required when calling the webhook. The data store tool simply retrieves all entries from the stock data store. To provide these in a usable format in the response, all entries are aggregated into an array, converted to JSON and sent back as webhook response. The array, called _stockLevels_, contains a list of always the ingredient type (_ingredientType_) and the current quantity in the stock (_quantityInStock_).

![Get Stock Levels](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetStockLevels_Array.PNG "Array Aggregator - Integromat Scenario")

The webhook response from the scenario is demonstrated using Postman in the image below:

![Get Stock Levels](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetStockLevels_Response.PNG "Response - Integromat Scenario")

##### Replenish Stock

Once the stock quantities have been reordered manually, the next step is to update the stock levels accordingly in the database. This is done using the Integromat Scenario displayed below:

![Replenish Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReplenishStock.PNG "Replenish Stock - Integromat Scenario")

As input to the Webhook is a list containing the five outputs generated by the decision table ([Determine if reorder required](#determine-if-reorder-required)) specifying which ingredient type has to be reordered. An example input is shown using Postman:

![Replenish Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReplenishStock_Input.PNG "Input - Integromat Scenario")

Depending whether the quantity had to be reordered, the data store tool of Integromat adds the reorded quantity directly to the existing stock levels. This is again done by combining multiple _IF()_ statements to avoid conflicts (shown below). There is no output generated in the Webhook response which is required for the process.

![Replenish Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReplenishStock_Update.PNG "Data store update - Integromat Scenario")

##### Mark order as complete

#### Chatbot

Describe main functionalities of the chatbot

### Further Improvement Potentials

- here we can mention something about process mining to find performance bottlenecks and improvement potentials.

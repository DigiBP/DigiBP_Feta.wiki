### Table of Contents
- [TO-BE Processes](#to-be-process)
  - [Main Process](#main-process)
    - [Starting the process](#starting-the-process)
    - [Getting the order details and sending confirmation](#getting-the-order-details-and-sending-confirmation)
    - [Validating the order](#validating-the-order)
    - [Flow depending on validity of the order](#flow-depending-on-validity-of-the-order)
    - [Managing invalid orders](#managing-invalid-orders)
      - [Add order to issue list and notify customer](#add-order-to-issue-list-afthend-notify-customer)
      - [Incident management chatbot and callback message](#incident-management-chatbot-and-callback-message)
    - [Adding the order to the database](#adding-the-order-to-the-database)
    - [Reserving the needed stock](#reserving-the-needed-stock)
    - [Baking / Creating the products](#baking--creating-the-products)
    - [Transferring the goods to the customer](#transferring-the-goods-to-the-customer)
    - [Marking the order as completed](#marking-the-order-as-completed)
  - [Reorder Stock](#reorder-stock)
   - [Data Storage](#data-storage)
     - [Google Sheets](#google-sheets)
       - [Incoming Orders](#incoming-orders)
       - [Issue-Resolution Mapping](#issue-resolution-mapping)
       - [Orders with Issues](#orders-with-issues)
       - [Ingredient List](#ingredient-list)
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
     - [Add Order to Database](#add-order-to-database)
     - [Convert Order to Ingredient Quantities](#convert-order-to-ingredient-quantities)
     - [Reserve Ingredient Quantities in Stock](#reserve-ingredient-quantities-in-stock)
     - [Get Stock Levels](#get-stock-levels)
     - [Replenish Stock](#replenish-stock)
     - [Mark order as complete](#mark-order-as-complete)
     - [Chatbot fulfillment](#chatbot-fulfillment)
       - [Fulfillment Incident Retriever Intent](#fulfillment-incident-retriever-intent)
       - [Fulfillment Resolution Intents (example)](#fulfillment-resolution-intents-example)
       - [Fulfillment Cancellation Intent](#fulfillment-cancellation-intent)
   - [Chatbot](#chatbot)

### TO-BE process

In the “TO-BE” process, many digitalization aspects, as discussed in [AS-IS Process](2-AS-IS/#digitalisation-potentials) are introduced. Instead of manually receiving the order from the customer, orders are now placed on a web shop. To keep it simple, the decision was made to offer three different products:

-	Sandwich
-	Croissant
-	Pastry

The customer enters the desired amounts of each product, customer information, preferred fulfillment (pick up or delivery), and fulfillment date. Once the order has been submitted by the customer, the process workflow engine is initiated. The order is first checked for validity and if compliant, added to the order database. If the order is invalid, a [Chatbot](#chatbot) is initiated to assist the user in modifying or canceling the order.
For all valid orders, the necessary ingredients required are reserved in the stock database. As proof-of-concept only the following five ingredients are used:

-	Ham
-	Butter
-	Salt
-	Sugar
-	Flour

Once these stocks have been reserved and removed from the stock database, the baker is notified to prepare the goods. When the goods are prepared, there are two possible ways to proceed. If the customer will pick up the order at the store, the products are kept at the bakery. If they should be delivered to a specified address, the goods will be prepared for the delivery. Once contact with the customer has been established, either at the bakery or upon arrival at the delivery location, the payment is made, and the goods handed over to the customer. Upon completion, an automated task marks the order as completed and the whole process ends.

In addition to the main process, a second process was developed, determining whether stock quantities of the ingredients need to be reordered. If this is the case, a manual task is created for the shop assistant to order new ingredients. When the goods have been received, a task updates the stock levels automatically.

#### Main Process

In the model below the new TO-BE model of the main process is depicted (Right-click the image and select "Open image in new tab" for more readability, otherwise use [Link to large image](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/TO-BE.png))

![Main Process](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/TO-BE.png "Main Process")

##### Starting the process

The process is started as soon as a new order is submitted through the web shop. As latter was not developed during this project, a Google Form was created to simulate the incoming orders from the customers. The inputs from the user are the following:

- Name (text)
- Email (text, must include an @)
- Fulfillment date (date)
- Sandwich Quantity (number)
- Croissant Quantity (number)
- Pastry Quantity (number)
- Delivery Required (Yes/No)
- If delivery required: Delivery address (text)

The form requires the user to enter an input for every field except for the delivery address. We assume that in a real web shop many more checks would apply, for example not being able to select a date from the past. However, for the simulation purpose of this project these are not implemented in the Google Form.

The Integromat Webhook [Listening for new orders](#listening-for-new-orders) watches the Google Form, adds the order details with a generated order ID to the [Incoming Orders](#incoming-orders) Google Sheet. Finally, a HTTP message is sent in order to start the process. Therefore, the start event of the process is a message event listening for messages with the name _m_newOrder_.

![Starting the process](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/se_newOrder.PNG "Starting the process")

##### Getting the order details and sending confirmation

Following the start event, the first task within the process _Get Order Details and send confirmation_ is a service task calling an Integromat Webhook ([Get order details and send confirmation](#get-order-details-and-send-confirmation)). As input payload, the order ID which was received through the message in the start event is parsed. The received outputs from the Integromat Webhook are all orders details, which are extracted from the JSON response and stored in variables in the process.

![Getting the order details and sending confirmation](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_getOrderDetailsSendConfirmation.PNG "Getting the order details and sending confirmation")

##### Validating the order

Once all order details have been stored in variables within the process, the next step is to determine whether the customers desired order is valid or not. For this, the task _Validate Order_ calls the decision table [Order Validation](#order-validation). As input to the task are the quantities of the three products specified by the customer, which are converted to numbers to avoid variable type conflicts. 

![Validating the order](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_orderValidation_1.PNG "Validating the order")

The two outputs of the decision table are stored in variables to be further used within the process.

![Validating the order](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_orderValidation_2.PNG "Validating the order")

##### Flow depending on validity of the order

Depending whether the order has been determined as valid or invalid, different paths are followed within the process. This determination is done within the flow by checking the output variable _valid_ from the decision table. 

![Flow depending on validity of the order](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/f_validOrder.PNG "Flow depending on validity of the order")

If the order is valid, no additional tasks occur, and the process goes straight to the next task [Adding the order to the database](#adding-the-order-to-the-database). For invalid orders (_valid == "FALSE"_) the tasks explained in [Managing invalid order](#managing-invalid-orders) are initiated. 

##### Managing invalid orders

![Managing invalid orders](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/TO-BE_invalidOrder.PNG "Managing invalid orders")

From the perspective of the main process, the branch which manages invalid orders (the part of the process which is framed in the red rectangle in the above image) is quite small as it encompasses to the two tasks _Add order to issue list and notify customer_ and _Incident management chatbot_. They are documented in more detail in the two subsequent sections [Add order to issue list and notify customer](#add-order-to-issue-list-and-notify-customer) and [Incident management chatbot and callback message](#incident-management-chatbot-and-callback-message).

The heavy lifting, or the actual incident management if you like, is done by the chatbot, which is essentially a external service that is called. The representation as a human task in the process model shown above is, thus neither strictly neccessary nor 100% correct from a modelling point of view. However, it serves its purpose perfectly fine as it helps people who look at the process model to understand that a chatbot is doing some work before the callback message is initiated which ultimately moves the process forward. More information about the chatbot can be found in the dedicated section [Chatbot](#chatbot).

###### Add order to issue list and notify customer

If an order is invalid in terms of the rule set enforced by the decision table [Order Validation](#order-validation), the service task _Add order to issue list and notify customer_ is triggered. It is implemented as a connector which sends a HTTP message to the webhook of the Integromat Scenario [Update issue list](#update-issue-list). The scenario adds the order to the Google Sheet [Orders with Issues](#orders-with-issues), where all order were issues were observed are stored and sends an email with a link, which points to the [Chatbot](#chatbot), to the customer. The following picture shows the content of the message that the service task sends to the webhook.

![Add order to issue list and notify customer](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Add_Order_Issue_List_Payload.jpg "Payload Add order to Issue List")

The payload simply consists of three variables: _orderId_, _name_ and _explanation_. The first two variables were created by the task [Getting the order details and sending confirmation](#getting-the-order-details-and-sending-confirmation) and the third variable is a result of the DMN table [Order Validation](#order-validation).

###### Incident management chatbot and callback message

As briefly touched before, the human task _incident management chatbot_ only serves as a representation so that anyone who looks at the process model recognizes that a chatbot is consulted at this point in the process. For the process execution this task is not really relevant since Camunda will simply send the token directly through it. 

To make sure that the process token is only sent to the gateway after the user has interacted with the chatbot, the intermediate timer event _callback from chatbot_ is used. It listens for any message that is sent to its technical name: _m_chatbotCallback_. 

During the process execution the message event is called by the Integromat Scenario which is used for [Chatbot fulfillment](#chatbot-fulfillment). If an intent which resolves the issue or cancels the order is triggered by the user during his interaction with the [Chatbot](#chatbot), the corresponding module in the Integromat Scenario sends a message to _m_chatbotCallback_ which looks like the one depicted in the picture below:

![Incident management chatbot and callback message](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-Callback-to-message-event.jpg "Callback from chatbot via integromat to _m_chatbotCallback_")

Hence, the message event receives a business key and the two process variables _orderId_ and _OrderStatus_. To keep things simple the orderId which is used on multiple occasions throughout the process is also used as business key to identify process instances. This helps Camunda to know which process instance should react to a incoming message in case multiple tokens are simulataneously waiting at the _m_chatbotCallback_ event.

The variable _OrderStatus_ is used to select the right pathway at the gateway. Consequently, the two branches after the gateway are each holding a condition which is implemented by an expression. 

![Incident management chatbot and callback message](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Camunda_callback_and_gateway.jpg "Gateway after callback from chatbot")

The branch which is labelled "Cancelled" leads to an endpoint and terminates the process instance. The corresponding expression is: ${OrderStatus == "Cancelled"}

The branch which is labelled "Resolved" leads back to the main path and the task _Add Order to Database_ . The corresponding expression is:${OrderStatus == "Resolved"}. 

##### Adding the order to the database

When the process reaches the task _Add Order to Database_, either after refining it via the chatbot or if it was valid to begin with, the next step is to add it to the Integromat Data store [Orders](#orders). The idea behind using Google Sheets to capture incoming orders in a first step, and then to only add them to the Integromat Data store has the following reason: The Google Sheets should contain all order that were ever received. In the Integromat Data store however, only the clean, valid orders that actually need fulfillment should be stored.
To add the valid order to the data store, an Integromat Webhook call is made ([Add Order to Database](#add-order-to-database)) with the order ID used in the Google Sheet as payload.

![Adding the order to the database](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_addOrderToDB.PNG "Adding the order to the database")

The output variable is the order ID of the order stored in the Integromat Data store, which is extracted from the JSON response of the Webhook.

##### Reserving the needed stock

When the order has successfully been added to the Integromat Datastore [Orders](#orders), the next task _Reserve needed Stocks_, removes the required stock quantities from the stock database ([Ingredient Stock](#ingredient-stock)), to fulfill the order. To simplify the main process, the decision was made to create a subprocess containing all steps: 

![Reserving the needed stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_reserveNeededStocks.PNG "Reserving the needed stock")

The first task, _Get Needed Ingredient Quantities_, derives the stock ingredient quantities required to fulfill the order. This is done by calling an Integromat Webhook [Convert Order to Ingredient Quantities](#convert-order-to-ingredient-quantities), with the order ID from the Integromat Data store as payload input. As output, the required quantities of all 5 ingredient types are derived.

The Webhook response is formatted as an array with sublists. therefore a JavaScript loop is required to capture the quantities and store them in the corresponding process variables. An example is shown for the required ham quantity in the Figure below. The JavaScript script loops through the list, checking for where the ingredient type is set to _"ham"_. Once found, the corresponding quantity attribute is stored in the process variable _hamQuantity_.

![Reserving the needed stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_getNeededIngredientQuantities.PNG "Reserving the needed stock")

In the second task, _Reserve Ingredients in Stock_, the required quantities received in the first task, are used as input to reduce the stock levels within the Stock database [Ingredient Stock](#ingredient-stock). Once again, an Integromat Webhook call is made ([Reserve Ingredient Quantities in Stock](#reserve-ingredient-quantities-in-stock)) with the five ingredient quantities as input.

![Reserving the needed stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_reserveIngredients.PNG "Reserving the needed stock")

##### Baking / Creating the products

Now that the required stock has been removed from the stock database, the next step for the baker is to bake / create the products from the order. For this, the user task _Bake/Prepare Order_ is assigned to the baker. To provide the baker with an overview of the order, the three different product quantities are displayed including the fulfillment date. With this, the baker is able to organize him- or herself in regards of fulfillment dates.

![Baking / Creating the products](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_bakePrepareOrder.PNG "Baking / Creating the products")

Using Camunda and logging in with baker user account, the following Figure shows an example of the task visible to the baker:

![Baking / Creating the products](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/ut_BakePrepareOrder.PNG "Baking / Creating the products - Baker user task")

##### Transferring the goods to the customer

Upon completion of preparing the order by the baker, the next user, the shop assistant is involved. All steps are shown in the Figure below, representing a part of the overall process:

![Transferring the goods to the customer](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/p_transferringGoods.PNG "Transferring the goods to the customer")

There exist a number of manual process which are shortly described below:

- _Prepare for Delivery / Pick-up_: The order is collected from the baker and prepared for the user
- _Drive to location_: Depending on whether the delivery option was selected, the shop assistant will drive to the specified address
- _Payment process_: The shop assistant handles the payment, either at store if the customer picks up the goods, or upon arriving at the specified delivery location.
- _Hand out goods_: Goods are handed over to the customer

The process determining whether the shop assistant needs to travel to a specified address, or wait for the customer to arrive at the shop is done by checking the process variable _deliveryRequired_ is checked. If _"Yes"_ the delivery is necessary, if _"No"_ the shop assistant can remain at the bakery and wait for the customer to arrive.

![Transferring the goods to the customer](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/f_deliveryRequired.PNG "Transferring the goods to the customer")

The final task for the shop assistant is once all the manual tasks have run, the payment has been handled and the goods handed over to the customer. _Confirm that order is fulfilled_ is a user task that requires the shop assistant to confirm that everything has run. The decision to include this step was made especially in regards to the payment, as currently it is simply a manual task and not further digitalized.

A form is displayed to the shop assistant, containing order information such as the order ID, name of the customer, and the ordered products. Additionally, another form field was created, just as additional confirmation for the customer that the order has been completed and is shown below:

![Transferring the goods to the customer](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_confirmOrderFulfilled.PNG "Transferring the goods to the customer")

The task is displayed in the Camunda task list as the following:

![Transferring the goods to the customer](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/ut_Confirm.PNG "Transferring the goods to the customer - Shopassistant user task")

##### Marking the order as completed

Upon confirmation by the shop assistant that the order has been fulfilled, the last task within the process, _Mark Order as complete_, is executed. The purpose hereby is to mark the order as completed within the Integromat Data store [Orders](#orders). By using the Integromat Webhook call [Mark order as complete](#mark-order-as-complete) and using the order ID from Integromat as payload, the order is marked as completed and the whole process comes to an end.

![Marking the order as completed](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/t_markOrderCompleted.PNG "Marking the order as completed")

#### Reorder Stock

To prevent stocks levels from running low, a second process was developed to tackle the challenge of stock management. Initially it was planned to create a process that is executed automatically every Thursday evening. However, the implementation did work as expected for simulation purposes. Therefore, the decision was made to set the start event as a normal start event, and let the process be executed manually. This also brings the advantage that when it is recognized that stock levels are running low quickly, the possibility exists to trigger the process manually.

In easy words, the process compares the current stock levels with defined thresholds. If the levels of certain ingredients fall beneath the thresholds, a user task is triggered to reorder these. Once the stocks have been received, an Integromat Webhook call updates the stock levels in the database and the process ends. The process is visualized in the figure below: 

![Reorder Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/ReorderStock.png "Reorder Stock")

Once the process is triggered, the first task, _Get Current Stock Levels_, uses an Integromat Webhook call ([Get Stock Levels](#get-stock-levels)) to retrieve all current stock levels of the five ingredients in the stock database. The outputs, meaning the five ingredient levels, are used as input for the second task, _Determine if reorder necessary_, which contains a decision table ([Determine if reorder required](#determine-if-reorder-required)). The output variable _reorderRequired_ from the decision table specifies the next step within the process. If no reorder is required, the process ends. If a reorder is necessary, a user task is triggered, displaying a form with the ingredients and the required quantities to reorder. Once the user has ordered and received the ingredients, the task is marked as complete. In the last step, the task _Update Stock levels_ updates the stock database ([Ingredient Stock](#ingredient-stock)) by adding the new quantities which were reordered, via an Integromat Webhook ([Replenish Stock](#replenish-stock)). The inputs to this task are again the outputs from the decision table.

A further step towards digitalization would be to completely automate the stock reordering process. However, as this subprocess operates within a small local bakery, it is expected that ingredients are purchased locally from small companies or farms which are not fully digitalized. Therefore, the decision was made to keep this as a user task.

#### Data storage

Two different types of data storage are used within this project: Google Sheets and Integromat Data stores. Not that especially for the Integromat Data stores, from a database perspective these tables would have to be separated and fully normalized. However, as this is not the focus in this project this did not take place for simplicity reasons.

##### Google Sheets

One Google Sheets file with 4 different sheets is used to capture the following data:
- All incoming orders
- Issue Resolution Mapping
- Orders with issues
- Ingredients list for the three products (Sandwich, Croissant, Pastry)

###### Incoming Orders

The sheet _Incoming Order_ contains all orders that were submitted via the Google Form, with an order ID which is generated by the Integromat Webhook [Listening for new orders](#listening-for-new-orders).

![Incoming Orders](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/GoogleSheets-IncomingOrder.PNG "Google Sheets - Incoming Order")

###### Issue-Resolution Mapping

The sheet _Issue-Resolution Mapping_ maps possible resolutions to each issue _explanation_ that can result from the DMN table [Order Validation](#order-validation). It is structured in a way that enables the Integromat Scenario which is used for the [Chatbot fulfillment](#chatbot-fulfillment) to generate a dynamic answer to the _Incident Retriever_ intent of the [Chatbot](#chatbot).

![Issue-Resolution Mapping](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/gs_issue_resolution_mapping.jpg "Google Sheets - Issue-Resolution Mapping")

###### Orders with Issues

The sheet _Orders with Issues_ contains the Order IDs, customer names and the issue reason (process variable = _explanation_) of orders in which an issue was detected by the DMN Table [Order Validation](#order-validation). 

![Orders with Issues](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/gs_orders_with_issues.jpg "Google Sheets - Orders with Issues")

Entries are added through the Integromat Scenario [Update issue list](#update-issue-list) which is initiated by the service task _Add order to issue list and notify customer_ which is described in the section [Add order to issue list and notify customer](#add-order-to-issue-list-afthend-notify-customer).

###### Ingredient List

The sheet _Ingredient List_ represents the ingredients and its quantity required to produce one unit of a product. Ingredients which have the value _All_ for the attribute _Product_ are required for all of the three products.

![Ingredient List](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/GoogleSheets-IngredientList.PNG "Google Sheets - Ingredient List")

##### Integromat Data stores

Two different Integromat Data stores were created for the following data:
- All valid orders to be fulfilled
- Stock database

###### Orders

The order data store contains all records, which have been validated, either just by the [Order Validation](#order-validation), or additionally with the help of the chatbot.

![Ingredient Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-orderRecords_ERD.PNG "Integromat - orderRecords Data Store ERD")

Each row represents an order as shown in the example using test data:

![Ingredient Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-orderRecords.PNG "Integromat - orderRecords Data Store")

Valid orders are added to the data store with the Webhook [Add Order to Database](#add-order-to-database). Once the order has been fulfilled, the order is marked as completed by the Webhook [Mark order as complete](#mark-order-as-complete).

###### Ingredient Stock

The ingredient stock contains the current stock levels of all ingredients. The data store consists of one table with the following structure:

![Ingredient Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-IngredientStock_ERD.PNG "Integromat - IngredientStock Data Store ERD")

As already mentioned in [TO-BE Process](#to-be-process), as proof-of-concept only five different ingredient types are used:

- Ham
- Butter
- Salt
- Sugar
- Flour

The image below shows how the data store looks like once in operation:

![Ingredient Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-IngredientStock.PNG "Integromat - IngredientStock Data Store")

During the process no new entries are ever created to the data store. Instead the _quantityInStock_ attribute is continuously reduced whenever quantities are removed to fulfill an order ([Reserve Ingredients](#reserve-ingredients)), or increased whenever the stock is replenished ([Reorder Stock](#reorder-stock)).

#### Decision tables

##### Order Validation

It would be easy to assume that all orders that reach the workflow engine are valid since the web shop enforces a multitude of checks and rules to ensure order validity. However, in order to learn as much as possible about potential uses of the tools at hand, the decision was made to do part of the order validation within Camunda.

The decision table _Order Validation_ checks whether DigiBakery is capable of fulfilling the customers wishes. The initial drafts of this DMN table were considerably more complex and included components which made production capability conditional on the remaining time until the order due date. However, this lead to numerous problems since no ERP component was availble to keep track of the passing of time or more precisely the passing of days, which would have been necessary for certain rules and timer events. Hence, in the _Order Validation_ was set up as follows:

![Order Validation](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/DMN_Order_Validation_cropped.jpg "DMN Table - Order Validation")

In essence, the table checks whether the ordered quantities remain below the maximum quantities for each product. Because the web shop is simulated with a Google Form and, hence, no restrictions are applied to the user order in the front-end, it is theoretically possible that the quantities of a particular order exceed the maximum quantities for more than one product and thus more than one rule of the DMN table would be "hit". This is why the hit policy "first" was selected to ensure that exactly one issue explanation is generated and passed along to the further tasks and to the chatbot. With this simplified approach it became viable to operationalise the whole process flow for incident management including the chatbot. So this can be seen as a successful "proof-of-concept" but there surely lies a lot of potential for improvement an expansion in this decision logic.


##### Determine if reorder required

In order to determine whether a reorder is necessary a decision table was created. For each of the five ingredients (ham, butter, salt, sugar, flour) a threshold level was defined:

- Ham: 5000 g
- Butter: 10'000 g
- Salt: 8000 g
- Sugar: 9000 g
- Flour: 10000 g

A total of 32 rules were created, covering all possible situations in which between zero and all five ingredients need to be reordered. An example of the first few rules are shown in the figure below:

![Determine if reorder required](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/SP-DMN-ReorderStock_1.PNG "Determine if reorder required")

The second figure shows possible outputs from the decision table. In every situation, a total of six variables are generated as output. The first one (_Reorder?_) determines if a reorder is necessary (used for the process flow within the subprocess [Reorder Stock](#reorder-stock)). This is always _TRUE_ when it is necessary to reorder an ingredient. The other five variables are linked to the five ingredients, specifying whether the ingredient has to be reordered.

![Determine if reorder required](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/SP-DMN-ReorderStock_2.PNG "Determine if reorder required")

Importantly to mention hereby, is the fact that only five ingredients are managed within our stock database. Therefore, the number of rules in the decision table remains rather small. In a real-world situation however, a stock database can contain 100+ ingredients. As a result, the decision table would have to contain an extremely high number of rules. Usually in this situation an ERP / Rule-based system is used to automate this part. The decision table developed in this situation is therefore simply a proof of concept on how it could work, but is not really suitable for real-world scenarios.

#### Integromat Webhooks

##### Listening for new orders

This Integromat Scenario is used as starting point to trigger the main process. The scenario is started whenever a new entry has been made in the Google Form.

![Listening for new orders](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-StartProcess.PNG "Listening for new orders")

In a first step, the Tools module is used to generate a order ID. This is done by using the _Row Order_ attribute, multiplying it by a 1000 and rounding it to avoid decimals. Logically, in a real world situation this would not be feasible, as the possibility that duplicate IDs are generated exists. However, for the situation of this project it was determined as sufficient.

![Listening for new orders](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-StartProcess_Tools.PNG "Listening for new orders")

In the next step, the entries and the generated order ID are transferred to the Google Sheet [Incoming Orders](#incoming-orders). For the field _OrderStatus_ the value _Processing_ is set, which is modified in the case that the chatbot needs to modify the order.

![Listening for new orders](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-StartProcess_GoogleSheets.PNG "Listening for new orders")

Finally, a HTTP request is sent to the process. The message name is matched with the one specified in [Starting the process](#starting-the-process), and the order ID is set as business key. The reason for setting a business key is for the chatbot when multiple orders are managed simultaneously. The order ID is also parsed as process variables to be used within the process.

![Listening for new orders](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-StartProcess_HTTP.PNG "Listening for new orders")

##### Get order details and send confirmation

The first step in processing the order is to return all order details to the process and send the customer a confirmation:

![Get order details and send confirmation](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetDetailsSendConfirmation.PNG "Get order details and send confirmation - Integromat Scenario")

As input to the Webhook, coming from the process is the order ID which was generated and parsed by the first Webhook [Listening for new orders](#listening-for-new-orders). An example is shown using Postman:

![Get order details and send confirmation](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetDetailsSendConfirmation_Input.PNG "Get order details and send confirmation - Input")

The order ID is used to retrieve the corresponding order in Google Sheets ([Incoming Orders](#incoming-orders)).

![Get order details and send confirmation](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetDetailsSendConfirmation_GoogleSheets.PNG "Get order details and send confirmation - Google Sheets")

In a next step, an email is sent to the customer confirming that the order has been received and is now being processed. Importantly hereby is that the order ID is included in the mail. Reason for this is because the customer will need it in case of an interaction with the chatbot is required. As sender email, bakery.digibp@gmail.com is used. 

![Get order details and send confirmation](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetDetailsSendConfirmation_Gmail.PNG "Get order details and send confirmation - Gmail")

A sample of the received Email is shown below:

<img src="https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/m_OrderConfirmed.png" width=50%>

The Webhook Response contains all order details in a JSON response. Even though not all of the variables are used within the process, the decision was made to include them in case the process is further developed in the future.

![Get order details and send confirmation](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetDetailsSendConfirmation_Response.PNG "Get order details and send confirmation - Response")

##### Update issue list

The integromat scenario _Update issue list_ is called by the service task [Add order to issue list and notify customer](#add-order-to-issue-list-afthend-notify-customer) and is the "actual" implementation of said service task since _Add order to issue list and notify customer_ is only a connector in Camunda. 

![Update issue list](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Update_issue_List_and_notify_customer.jpg "Integromat Scenario - Update Issue List")

The scenario starts with a custom webhook which expects a JSON file with the three variables _orderId_, _name_ and _explanation_. The communication between Camunda and this webhook is documented under [Add order to issue list and notify customer](#add-order-to-issue-list-and-notify-customer).

The second module of the scenario adds a new row to the Google Sheet [Orders with Issues](#orders-with-issues) and fills the three variables _orderId_, _name_ and _explanation_ that the webhook received in the columns A, B & C respectively of that newly created row. 

Module three and four of this scenario are needed to automatically generate an email to the customer in order to inform about the issue which arose with the order that was placed. Therefore, the third module takes the _orderId_ and looks for the corresponding row in the Google Sheet [Incoming Orders](#incoming-orders). The fourth module uses the data from cells in that row as building blocks for the email that is generated and sent to the customer. The following picture shows the parameters that were set for the said fourth module.

![Update issue list](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Issue_Email_module.jpg "Integromat Scenario - Update Issue List - Gmail Module")

Perhaps most importantly, the email address of the customer is read from the Google Sheet [Incoming Orders](#incoming-orders). But also many other fields are used such as the orderID, the customers name and details of the original order. 

Furthermore the link to the [DigiBakery Concierge](https://digibakery-concierge.herokuapp.com/) (the deployed version of the [Chatbot](#chatbot)) is hard coded as must always be included in order to guide the customer to its location and to allow him or her to access it when he or she finds the time to do so.

HTML Tags are used to format the body of the email. Like this the message looks a little nicer for the recipient and the link can be made active.

##### Add Order to Database

When the order has been determined valid, the next step is to transfer the order from the Google Sheet in the Integromat Data store ([Orders](#orders)). This is done by the following Integromat Scenario:

![Add Order to Database](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-AddOrderToDB.PNG "Add Order to Database")

Identical to [Get order details and send confirmation](#get-order-details-and-send-confirmation), the order ID is received as input and the corresponding order row in the Google Sheet ([Incoming Orders](#incoming-orders)) retrieved.

![Add Order to Database](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-AddOrderToDB_DataStore.PNG "Add Order to Database")

The retrieved cells are used as inputs to create a new entry to the data store. Logically, the attribute _completed_ is set to _false_ by default, as the order has not been fulfilled yet at that stage.

![Add Order to Database](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-AddOrderToDB_Response.PNG "Add Order to Database")

As response, the ID of the order in the Data store is returned.

##### Convert Order to Ingredient Quantities

Once the order has been added to the database and is ready to be fulfilled the first step is to calculate the number of ingredients required. This is done by the following Integromat Scenario:

![Convert Order to Ingredient Quantities](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetIngredientQuantities.PNG "Get Ingredient Quantities - Integromat Scenario")

The ID of the specific order is required as input to the Webhook. An example is shown below using Postman:

![Convert Order to Ingredient Quantities](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetIngredientQuantities_Input.PNG "Get Ingredient Quantities - Integromat Scenario")

In a first step the quantities of sandwiches, croissants, and pastries are retrieved from the order database ([Orders](#orders)). Secondly, the ingredients list is retrieved from Google Sheets ([Ingredient List](#ingredient-list)). There is no filter set, as all ingredients from the list must be considered. As output for the Webhook response, an array is created and converted to JSON. The array contains a list, containing two variables, for each ingredient type. The first variable (_ingredient_) determines the type of ingredient, and the second one (_quantitiy_) specifies the quantity required to fulfill the order. This quantity is calculated with the following formula:

- quantity per unit * quantity of the order

To avoid multiplying every ingredient with the quantity of sandwiches, croissants, and pastries, _IF()_ statements were combined. For ingredients which apply to all products, the total sum is used as a multiplier. The _IF()_ statements are visualized in the Figure below:

![Convert Order to Ingredient Quantities](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetIngredientQuantities_Array.PNG "Get Ingredient Quantities - Integromat Scenario")

An example of the Webhook response is demonstrated below using Postman:

![Convert Order to Ingredient Quantities](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetIngredientQuantities_Output.PNG "Get Ingredient Quantities - Integromat Scenario")

##### Reserve Ingredient Quantities in Stock

Once the required quantities of each ingredient to fulfill the order have been calculated by the Integromat Scenario [Convert Order to Ingredients Quantities](#convert-order-to-ingredient-quantities), the next step is to reserve these quantities from the stock to avoid conflicts. This is done by using the scenario depicted below:

![Reserve Ingredient Quantities from Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReserveIngredients.PNG "Reserve Ingredient Quantities - Integromat Scenario")

As input to the Webhook, coming from the process [Reserve Ingredients](#reserve-ingredients), is a list with all quantities required. An example input is shown below using Postman.

![Reserve Ingredient Quantities from Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReserveIngredients_Input.PNG "Reserve Ingredient Quantities - Input")

This list is used to subtract the quantities from the data store. Multiple _IF()_ statements were combined to make sure that the quantities are subtracted from the corresponding ingredient level, and is shown in the Figure below. No output is generated in the webhook response as the process [Reserve Ingredients](#reserve-ingredients) ends after this step.

![Reserve Ingredient Quantities from Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReserveIngredients_Update.PNG "Reserve Ingredient Quantities - Datastore update")

##### Get Stock Levels

In order to retrieve the current stock levels of the stock data store, the following scenario was created:

![Get Stock Levels](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetStockLevels.PNG "Get Stock Levels - Integromat Scenario")

No input is required when calling the webhook. The data store tool simply retrieves all entries from the stock data store. To provide these in a usable format in the response, all entries are aggregated into an array, converted to JSON, and sent back as a webhook response. The array, called _stockLevels_, contains a list of always the ingredient type (_ingredientType_) and the current quantity in the stock (_quantityInStock_).

![Get Stock Levels](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetStockLevels_Array.PNG "Array Aggregator - Integromat Scenario")

The webhook response from the scenario is demonstrated using Postman in the image below:

![Get Stock Levels](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-GetStockLevels_Response.PNG "Response - Integromat Scenario")

##### Replenish Stock

Once the stock quantities have been reordered and received by the shop assistant, the next step is to update the stock levels accordingly in the database. This is done using the Integromat Scenario displayed below:

![Replenish Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReplenishStock.PNG "Replenish Stock - Integromat Scenario")

As input to the Webhook is a list containing the five outputs generated by the decision table ([Determine if reorder required](#determine-if-reorder-required)) specifying which ingredient type has to be reordered. An example of input is shown using Postman:

![Replenish Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReplenishStock_Input.PNG "Input - Integromat Scenario")

Depending on whether the quantity had to be reordered, the data store tool of Integromat adds the reordered quantity directly to the existing stock levels. This is again done by combining multiple _IF()_ statements to avoid conflicts (shown below). There is no output generated in the Webhook response which is required for the process.

![Replenish Stock](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-ReplenishStock_Update.PNG "Data store update - Integromat Scenario")

##### Mark order as complete

When the order been fulfilled, the last step in the process is to mark the order as complete. By using the following Integromat scenario with the order ID as input (identical as shown in [Convert Order to Ingredient Quantities](#convert-order-to-ingredient-quantities)):

![Mark order as complete](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat-MarkOrderComplete.PNG "Mark order as complete - Integromat Scenario")

The scenario retrieves the data record from [Orders](#orders), based on the provided order ID. The data record is modified by setting the completed attribute to _true_. There is no specific output response generated, as the main process will come to end after this Webhook.

##### Chatbot fulfillment

The integromat scenario _Chatbot fulfillment_ helps the [Chatbot](#chatbot) to fulfill whishes of the user. The following picture provides an overview of its structure.

![Chatbot fulfillment](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment.jpg "Chatbot fulfillment - Scenario Structure Overview")

A single custom webhook is used as a common entry point for all requests of the [Chatbot](#chatbot). Afterwards a router is employed divide the further steps of the scenario in multiple branches. Filters are used to make sure that only one (and of course the right one) branch of the scenario is executed. For this we make use of the intent name that is detected by Dialogflow (further described in the dedicated [Chatbot](#chatbot) section), and received by the webhook of this scenario. The following picture shows an example of such a filter to select the right branch after the router:

![Chatbot fulfillment](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Chatbot_Fulfilment_Branch_Filter.jpg "Chatbot fulfillment - Filters to select path after Router (example)")

The paths after the router can be organised into three categories:
* 1 branch which retreives the incident or issue reason to enable a dynamic answer by the chatbot in relation to what was wrong with the customer's order
* 3 branches which resolve the issue at hand by making changes to the order and continue the process instance by sending a message to the message event _m_chatbotCallback_.
* 1 branch which cancels the order and continues the process instance by sending a message to the message event _m_chatbotCallback_.

All of these three types are described in more detail in the following three sections.

###### Fulfillment Incident Retriever Intent

This section focusses on the part of the chatbot fulfillment integromat scenario which enables the fulfillment of the [Chatbot](#chatbot) intent with the display name _Incident Retriever_. This part is highlighted in the picture below.

![Fulfillment Incident Retriever Intent](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment_Incident_Retriever.jpg "Chatbot fulfillment - Incident Retriever Intent")

After the webhook was called and the router was passed as described in the previous section [Chatbot fulfillment](#chatbot-fulfillment), the continuing branch is selected based on the filters which are placed on each branch. The filters are also described more in depth in the aforementionned section [Chatbot fulfillment](#chatbot-fulfillment). 

The filter on this branch of the scenario checks whether the display name of the intent, which Dialogflow sent to the scenario's webhook, is equalt to _Incident Retriever_. 

If this is the case the first module of this branch is activated. It uses the order ID, which the customer provided as input during the conversation with the [Chatbot](#chatbot), to select a row from the Google Sheet [Orders with Issues](#orders-with-issues). 

Then, the next module is activated which again reads from a row in the Google Sheet. However this time the Google Sheet [Issue-Resolution Mapping](#issue-resolution-mapping) is consulted. The module uses the issue annotation which was found in the previous module to select a row in the Google Sheet [Issue-Resolution Mapping](#issue-resolution-mapping).

Finally the third module, generates a webhook response by inserting elements from both previously searched google sheets ([Orders with Issues](#orders-with-issues) & [Issue-Resolution Mapping](#issue-resolution-mapping)) into a response template which is shown in the picture below.

![Fulfillment Incident Retriever Intent](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment_Webhook_Response_Incident_Retriever.jpg "Chatbot fulfillment - Incident Retriever Intent - Webhook Response")

The response is sent in JSON format (see parameters in the header fields). Within the body, the object _fulfillmentText_ is defined in order to let Dialogflow know, that it should use the webhook response as an answer to the active intent.

###### Fulfillment Resolution Intents (example)

This section focusses on the part of the chatbot fulfillment Integromat Scenario which enables the fulfillment of the [Chatbot](#chatbot) intents which resolve the issue for the customer by adjusting the order and sending a message to Camunda. Their display names are _Incident Retriever - Reduce-to-150-sandwiches_, _Incident Retriever - reduce to 450 croissants_ and _Incident Retriever - *reduce to 300 pastries*_. This part is highlighted in the picture below.

![Fulfillment Resolution Intents (example)](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment_Resolution_Intents.jpg "Chatbot fulfillment - Resolution Intents")

After the webhook was called and the router was passed as described in the previous section [Chatbot fulfillment](#chatbot-fulfillment), the continuing branch is selected based on the filters which are placed on each branch. The filters are also described more in-depth in the aforementionned section [Chatbot fulfillment](#chatbot-fulfillment). 

All three branches of this type have the same structure. Firstly, the Google Sheet [Incoming Orders](#incoming-orders) is opened and the _OrderID_ which the user gave as input during his conversation with the [Chatbot](#chatbot), is used to select the corresponding row.

The next module _update a row_ opens the same Google Sheet and updates the row which was selected by the previous module by re-using its _Row number_. The picture shows an example of the parameters in such a module.

![Fulfillment Resolution Intents (example)](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment_Resolution_Intents_Update_Row.jpg "Chatbot fulfillment - Resolution Intents - Module Update a Row")

The only difference between the three branches lies in the values for the fields _Sandwich Quantitiy_, _Croissant Quantity_ & _Pastry Quantity_. Each branch sets a different product to its maximum capacity because these branches resolve a situation where a customer has ordered more of a given product than DigiBakery can produce. 

In all three of these branches the update a row_ module sets the _OrderStatus_ to _Resolved_ because the issue is resolved after the execution and the process instance can continue. In order to let Camunda know that the process can continue the third module sends a HTTP request to the intermediate message event (catching) with the name _m_chatbotCallback_. The content of this module (or the content of the HTTP request) is described under [Incident management chatbot and callback message](#incident-management-chatbot-and-callback-message). 

Finally, the last module sends a response back to Dialogflow which contains a _fulfillmentText_ object that Dialogflow can use as a response to the user's intent. 

![Fulfillment Resolution Intents (example)](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment_Resolution_Intents_Webhook_Response.jpg "Chatbot fulfillment - Resolution Intents - Webhook Response")

###### Fulfillment Cancellation Intent

This section focusses on the part of the chatbot fulfillment integromat scenario which enables the fulfillment of the [Chatbot](#chatbot) intent with the display name _Incident Retriever - Cancel_. This part is highlighted in the picture below.

![Fulfillment Cancellation Intent](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment_Cancellation_Intent.jpg "Chatbot fulfillment - Cancellation Intent")

After the webhook was called and the router was passed as described in the previous section [Chatbot fulfillment](#chatbot-fulfillment), the continuing branch is selected based on the filters which are placed on each branch. The filters are also described more in-depth in the aforementionned section [Chatbot fulfillment](#chatbot-fulfillment). 

The first module works exactly like the first module in the [Fulfillment Resolution Intents (example)](#fulfillment-resolution-intents-(example)) as it uses the _OrderID_, which the customer provided during the interaction with the chatbot, to select a row from the Google Sheet [Incoming Orders](#incoming-orders).

The second module also works nearly exactly like in the [Fulfillment Resolution Intents (example)](#fulfillment-resolution-intents-(example)). Again the _Row number_ from the preceding module is used. However, none of the product quantitiy fields is updated and the _OrderStatus_ is now set to _Cancelled_ instead of _Resolved_.

![Fulfillment Cancellation Intent](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment_Cancellation_Intent_Update_Row.jpg "Chatbot fulfillment - Cancellation Intent - Module Update a Row")

The third module sends a message to the intermediate message event _m_chatbotCallback_ which looks like the one depcited in the picture below:

![Fulfillment Cancellation Intent](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment_Cancellation_Intent_HTTP_Callback.jpg "Chatbot fulfillment - Cancellation Intent - Callback to Camunda")

More details about the callback interaction between the Integromat Scenario and Camunda can be found under [Incident management chatbot and callback message](#incident-management-chatbot-and-callback-message). 

Finally the last module sends a response back to Dialogflow which contains a _fulfillmentText_ object that Dialogflow can use as a response to the user's intent. 

![Fulfillment Cancellation Intent](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Integromat_Structure_Chatbot_Fulfillment_Cancellation_Intent_Webhook_Response.jpg "Chatbot fulfillment - Cancellation Intent - Webhook Response")

#### Chatbot

Basics:

* The chatbot is implemented using Dialogflow. 
* It is deployed as a Heroku app and can be accessed via the web-link [DigiBakery Concierge](https://digibakery-concierge.herokuapp.com/).
* It is initiated by customers who receive the link via email after the service task documented under [Add order to issue list and notify customer](#add-order-to-issue-list-afthend-notify-customer) was executed.

The basic structure of intents is setup as follows:

![Chatbot](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Dialogflow_Intents.jpg "Chatbot - Structure of Intents")

* The _Default Fallback Intent_ is triggered whenever Dialogflow fails to map the user's input to an intent. It asks the user to rephrase his or her need.
* The _Default Welcome Intent_ is triggered when the user initiates the conversation with any kind of traditional greeting such as Hi, Hello There, or Hey. It always responds with the same pre-defined text answer.
* The _Escalation_ intent is activated if the user expresses frustration with sentences like "This is useless" and responds with contact information of real people who can help the user.
* The _Goodbye_ intent is activated if the user types some kind of farewell to end the conversation. If this happens the chatbot answers with "Bye, have a nice day!" or "May the toast be with you!".
* The _Incident Retriever_ intent is activated if the user provides a number that can be an _OrderID_. The number is then saved as a parameter with the name _OrderID_ (see picture below). If the parameter is not detected, a prompt is executed to explain the user where he or she can find the OrderID. The response is genereated by the Integromat Scenario [Fulfillment Incident Retriever Intent](#fulfillment-incident-retriever-intent).

![Chatbot](https://github.com/DigiBP/DigiBP_Feta/blob/master/src/main/resources/images/Dialogflow_Incident_Retriever_Parameters.jpg "Chatbot - Parameters of Incident Retriever Intent")

* The three follow-up intents _Incident Retriever - *reduce to 300 pastries*_, _Incident Retriever - reduce to 450 croissants_ and _Incident Retriever - Reduce-to-150-sandwiches_ are activated if the user follows-up after the _Incident Retriever_ intent with the name of one of these follow-up intents. One of these intent names is suggested to the user in the response to the _Incident Retriever_ intent. Because it did not succeed in making sure that the _OrderID_ is transmitted in the context after the _Incident Retriever_ intent, these three intents each execute a prompt asking the user to provide the OrderID again. The prompts are written in a cuteish funny way to make sure that the user is not annoyed and maybe even entertained by the repeated request. The fulfillment is described under [Fulfillment Resolution Intents (example)](#fulfillment-resolution-intents-(example)). The response is also generated as part of the fulfillment scenario in Integromat.
* The _Incident Retriever - Cancel_ intent is activated if the user follows-up after the _Incident Retriever_ intent with "I want to cancel my order" or something similar. Because we did not succeed making sure that the _OrderID_ is transmitted in the context after the _Incident Retriever_ intent, this intent executes a prompt asking the user to provide the OrderID again. The prompt is written in a very polite way and lets the chatbot tell the user "I want to be sure that I delete the right order. Can you give me your Order-ID again?". The fulfillment is described under [Fulfillment Cancellation Intent](#fulfillment-cancellation-intent). The response is also generated as part of the fulfillment scenario in Integromat.
### Table of Contents
- [Incremental Improvement Potentials](#incremental-improvement-potentials)
- [Continual Improvement Potentials](#continual-improvement-potentials)
  - [KPI-based reports](#kpi-based-reports)
  - [Service Level Agreement (SLA) status indicators](#service-level-agreement-sla-status-indicators)
  - [Process mining](#process-mining)

### Incremental Improvement Potentials

The developed process for the bakery still has many potentials for further development. A list of all these potentials are shown below:

- Handling incoming orders:
  - As already touched in the previous chapters, in a real-world situation one would assume that all validity checks are already made, before the customer can even place the order. This would therefore, make the caputuring of incoming orders in the Google Sheet obsolete. A recommendation is therefore, to develop a competent web shop. As result of this, the first few tasks of the main process would need to be reworked.
- Reordering:
  - The process of reordering stock ingredients currently requires the user to manually reorder the goods in predefined bulk quantities from the suppliers. Once it is confirmed that all suppliers are fully digitalized an interface to their systems could be created in order to trigger the reorders automatically. This would be ideally realised with ERP systems.
- Chatbot:
  - The chatbot currently experiences difficulties with parsing the provided order ID throughout the whole conversation with the customer. By resolving this, the customer would experience an even smoother communication flow.
  - As mentioned for the handling of incoming orders, if the order validation is already conducted in the web shop, the chatbot would have no need to further modify orders. Therefore, theoretically the chatbot would become unused and could potentially be removed. However, it could still serve a purpose in order to help customer wanting to make last minute changes and therefore the removal should be considered carefully.

### Continual Improvement Potentials

Continual Improvement measures will be put in place to ensure that there is an ongoing effort to improve products, services, or processes. Business processes are constantly evaluated and improved in the light of their efficiency, effectiveness, and flexibility. Building up tools for evaluating the effectiveness of the Workflow Management System (WfMS) will assist the Company in its efforts for the implementation of continual improvement measures.

#### KPI-based reports

A robust KPI-based reporting function in the WfMS will provide a visualization of the performance of the system and analyze where the bottlenecks are and where to focus the attention for improvements. For example, in the stock management process, it is best practice to measure the number of "Stock out" cases. Stockout means a situation when an item is out of stock. The stock could be traced to the timing of running the Reorder point once a week. If this contributes to a stock-out situation of some baking ingredients, then, perhaps the timing frequency should be changed.

#### Service Level Agreement (SLA) status indicators
SLA indicators provide information on which of the workflows that are running simultaneously need immediate attention, and which ones can wait while other tasks are being handled. Providing alert mechanisms by using color-codes in the dashboard or a similar tool will help draw attention to the most pressing workflows. In the order management process, the order is validated to check if an order needs to be remediated through the Chatbot or not. If the validation process causes a bottleneck in the entire Order management process, an alert will be displayed on the dashboard. 

#### Process mining 
Process mining can help organizations capture information from enterprise transaction systems and provides details and data-driven information about how key processes are performing. With process mining, it would be possible to reconstruct and analyze business processes based on digital traces in IT systems called EVENTLOG. The EVENTLOG makes it visible how system-mediated work is happening, including who did it, how long it takes, and how it departs from the average. Incorporating AI algorithms can detect the root causes of variation - for example, it might point out that every time the order is validated with the customer via Chatbot, the process is slowed down considerably. 

Applying the above-mentioned tools will help analyze the current state of business process performance, identify areas of improvement, and assess the results of process improvements. This will reinforce the Company's dedication to data-driven decision making in its journey towards the digitalization of its business processes. 
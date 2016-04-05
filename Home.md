# Easy Order

This easy order system (which can be used in various eCommerce platforms) is implemented with **state machine based workflows**. The workflows control the states of the entities (order or items in the order), what actions can be applied by what roles (buyer, seller, platform) when the entity is in a certain action, the next state and available roles and actions. This order system can be used as middleware in various order centers in eCommerce platforms. 

This order system helps you manage the delicate and complex part of your order centers such as the state transitioning, while you can keep other info such as shipping address or contact phone nubmer in your own order centers. It is particularly suited for Chinese types of eCommerce platforms, where there are very complex refund and return workflows (for example, taobao) or any complex workflow systems that are hard to be modeled using BPMN workflows. When you find it difficult to draw your workflow diagrams, maybe this state machine based workflow can be of help.

The order system also supports **commodity snapshot** feature. And the snapshot class can be passed by the external order center into this easy order system. 

Two types of order systems (product order--buying of physical product such as yoga mat, service order--buying of service such as yoga training) are implemented in the order system as examples. Their state machines can be viewed at:
https://github.com/yejia/order_system/blob/master/product_order/state_machines.txt
https://github.com/yejia/order_system/blob/master/service_order/state_machines.txt

The database can be initialized by these state machines. It is easy to do so in django by creating fixtures.

As you can see from above examples, the state machine table supports **merging of several states** together. For example, for this entry: ('P', 'item finished refund', 'FP,FS,HS,ST', 'WR', 'FR', 'refund_finished'), this has merged "FP", "FS", "HS", "ST" states together so you don't have to create several rows in the database table. 

The state machine table also supports **wildcard '*'**, which matches to any state. 

Webapps of order centers can be built with this easy order system as the middleware. The **web display** (for example, link or button) of actions available to the entities (orders or items in the orders) on the order centers can be automatically generated and displayed using django templates. If no custom template is provided for a specific action, the default one is used.

When an order center uses this order system, it can call `Order_System.get_status(order_id)` to get the status of order, items and so on, including actions available to each role now. Actions on the order system can be done by `Order_System.goto_next(order_id, role, order_action, item_action, item_id, **kwargs)`. Or you can get the individual order object, and use it accordingly.

This order system support different types of orders. You can define your custom types of orders that are suited for your platform. You can get your type of Order_System by: `get_order_system(order_type)`


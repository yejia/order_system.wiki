This order system is implemented with state machine supported workflow. The workflow controls the states of the order and the items in the order, what actions can be applied by what roles when the order is in a certain action, the next state and available roles and actions. Two type of orders, product order and service order, are implemented as examples. This order system can be used as middleware in various order centers in ecommerce platforms. 

This order system helps you manage the delicate and complex part of your order centers such as the state transitioning, while you can keep other info such as shipping address in your own order centers. It is particularly suited for Chinese eCommerce platforms, where there are very complex refund and return workflows. 

The order system also supports commodity snapshot feature. And the snapshot class can be passed by the external order center into the order system. 

Two types of order systems (product order--buying of physical product such as yoga mat, service order--buying of service such as yoga training) are implemented in the order system as examples. Their state machines can be viewed through their table creating sql files: https://github.com/yejia/order_system/blob/master/product_order/sql/product_order.sql
https://github.com/yejia/order_system/blob/master/service_order/sql/order_state_machine.sql

The state machine table supports merging of several states together, for example, ('P', 'item finished refund', 'FP,FS,HS,ST', 'WR', 'FR', 'refund_finished'), this has merged "FP", "FS", "HS", "ST" together so you don't have to create several rows in the database table. 

The state machine table also supports wildcard '*', which matches to any state. 

The display (for example, link or button) of actions on the order centers can be automatically generated based on django template system. If no custom template is provided for a specific action, the default one is used.

When order center uses this order system, it can call `Order_System.get_status(order_id)` to get the status of order, items and so on, including actions available to each role now. Action on the order system can be done by `Order_System.goto_next(order_id, role, order_action, item_action, item_id, **kwargs)`. 

This order system support different types of orders. You can get your type of Order_System by: `get_order_system(order_type)`


+----+---------------+---------------------------------------+---------------+------------+----------------------------+
| id | operator_role | action                                | current_state | next_state | post_action                |
+----+---------------+---------------------------------------+---------------+------------+----------------------------+
|  1 | B             | create order                          |               | WP         | order_created              |
|  2 | B             | cancel order                          | WP            | CT         |                            |
|  3 | B             | make payment                          | WP            | WP         |                            |
|  4 | S             | change shipping fee                   | WP            | WP         |                            |
|  5 | P             | no payment                            | WP            | CT         |                            |
|  6 | P             | payment successful                    | WP            | FP         | order_paid                 |
|  7 | S             | ship the order                        | FP            | FS         | order_shipped              |
|  8 | S             | change shipping addr                  | FP            | FP         |                            |
|  9 | B             | confirm reception of order            | FS            | ST         | transaction_successful     |
| 10 | P             | auto ack reception of order           | FS            | ST         | transaction_successful     |
| 11 | B             | extend auto acking reception of order | FS            | FS         | buyer_extend_shipping_ack  |
| 12 | S             | extend auto acking reception of order | FS            | FS         | seller_extend_shipping_ack |
| 13 | P             | all items done with refund            | ST            | WA         |                            |
| 14 | P             | no refund request                     | ST            | WA         |                            |
| 15 | P             | finished accounting                   | WA            | FA         |                            |
| 16 | P             | all items refunded                    | ST,FS,FP      | CT         |                            |
| 17 | P             | processing refund                     | FP            | HS         |                            |
| 18 | P             | no more open refund                   | FS            | ST         | transaction_successful     |
| 19 | P             | no more open refund                   | ST            | WA         |                            |
| 20 | P             | item finished refund                  | HS            | FP         |                            |
+----+---------------+---------------------------------------+---------------+------------+----------------------------+


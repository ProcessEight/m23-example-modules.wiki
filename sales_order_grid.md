# Refreshing the data in `sales_order_grid`

- On order submit in admin, `sales_order_process_relation` event is triggered
- Which calls `\Magento\Sales\Model\ResourceModel\Grid::refresh`.
- Which generates an `INSERT INTO sales_order_grid SELECT ...` SQL query, which populates the `sales_order_grid` table
- The `SELECT` part of that query looks like this:
```mysql
SELECT sales_order.entity_id                                     AS `entity_id`,
       sales_order.status                                        AS `status`,
       sales_order.store_id                                      AS `store_id`,
       sales_order.store_name                                    AS `store_name`,
       sales_order.customer_id                                   AS `customer_id`,
       sales_order.base_grand_total                              AS `base_grand_total`,
       sales_order.base_total_paid                               AS `base_total_paid`,
       sales_order.grand_total                                   AS `grand_total`,
       sales_order.total_paid                                    AS `total_paid`,
       sales_order.increment_id                                  AS `increment_id`,
       sales_order.base_currency_code                            AS `base_currency_code`,
       sales_order.order_currency_code                           AS `order_currency_code`,
       TRIM(CONCAT_WS(' ', IF(`sales_shipping_address`.`firstname` <> '', `sales_shipping_address`.`firstname`, NULL),
                      IF(`sales_shipping_address`.`lastname` <> '', `sales_shipping_address`.`lastname`,
                         NULL)))                                 AS `shipping_name`,
       TRIM(CONCAT_WS(' ', IF(`sales_billing_address`.`firstname` <> '', `sales_billing_address`.`firstname`, NULL),
                      IF(`sales_billing_address`.`lastname` <> '', `sales_billing_address`.`lastname`,
                         NULL)))                                 AS `billing_name`,
       sales_order.created_at                                    AS `created_at`,
       sales_order.updated_at                                    AS `updated_at`,
       TRIM(CONCAT_WS(' ', IF(`sales_billing_address`.`company` <> '', `sales_billing_address`.`company`, NULL),
                      IF(`sales_billing_address`.`street` <> '', `sales_billing_address`.`street`, NULL),
                      IF(`sales_billing_address`.`city` <> '', `sales_billing_address`.`city`, NULL),
                      IF(`sales_billing_address`.`region` <> '', `sales_billing_address`.`region`, NULL),
                      IF(`sales_billing_address`.`postcode` <> '', `sales_billing_address`.`postcode`,
                         NULL)))                                 AS `billing_address`,
       TRIM(CONCAT_WS(' ', IF(`sales_shipping_address`.`company` <> '', `sales_shipping_address`.`company`, NULL),
                      IF(`sales_shipping_address`.`street` <> '', `sales_shipping_address`.`street`, NULL),
                      IF(`sales_shipping_address`.`city` <> '', `sales_shipping_address`.`city`, NULL),
                      IF(`sales_shipping_address`.`region` <> '', `sales_shipping_address`.`region`, NULL),
                      IF(`sales_shipping_address`.`postcode` <> '', `sales_shipping_address`.`postcode`,
                         NULL)))                                 AS `shipping_address`,
       sales_order.shipping_description                          AS `shipping_information`,
       sales_order.customer_email                                AS `customer_email`,
       sales_order.customer_group_id                             AS `customer_group`,
       sales_order.base_subtotal                                 AS `subtotal`,
       sales_order.base_shipping_amount                          AS `shipping_and_handling`,
       TRIM(CONCAT_WS(' ', IF(`sales_order`.`customer_firstname` <> '', `sales_order`.`customer_firstname`, NULL),
                      IF(`sales_order`.`customer_lastname` <> '', `sales_order`.`customer_lastname`,
                         NULL)))                                 AS `customer_name`,
       sales_order_payment.method                                AS `payment_method`,
       sales_order.total_refunded                                AS `total_refunded`,
       sales_order.admin_user                                    AS `admin_user`,
       sales_order.delivery_date                                 AS `delivery_date`,
       sales_order.delivery_slot                                 AS `delivery_slot`,
       pavingdirect_ordertypes_order_to_order_type.order_type_id AS `order_type_id`
FROM `sales_order`
         LEFT JOIN `sales_order_address` AS `sales_shipping_address`
                   ON sales_order.shipping_address_id = sales_shipping_address.entity_id
         LEFT JOIN `sales_order_address` AS `sales_billing_address`
                   ON sales_order.billing_address_id = sales_billing_address.entity_id
         LEFT JOIN `sales_order_payment` ON sales_order.entity_id = sales_order_payment.parent_id
         LEFT JOIN `pavingdirect_ordertypes_order_to_order_type` AS `order_type_id`
                   ON sales_order.entity_id = order_type_id.order_id
```
Which is pretty gnarly.
- The `LEFT JOINS` in there are defined in XML (of course). Most of them are defined in the core file `<Magento_Sales>/etc/di.xml`
- This file _must_ be in the global area (i.e. `etc/di.xml`) because that is where the version in `Magento_Sales` module is defined and which our XML will be merged into. If it is located in `etc/adminhtml/di.xml`, then the XML from `<Magento_Sales>/etc/di.xml` won't be merged in (different app area!). When creating an order, the `sales_order_process_relation` event is dispatched, which tries to update the `sales_order_grid` by generating an SQL query to do so. Running this query will trigger an SQL error because the data from the other joins needed to populate the `sales_order_grid` table won't be present.
- The column_alias (`order_type_id` in this example) must be the exact name of the column in sales_order_grid, otherwise the SQL query generated to populate that table will fail, because the `INSERT INTO sales_order_grid (order_type_id)` and `ON DUPLICATE KEY UPDATE order_type_id = VALUES(order_type_id)` parts of the query do not accept aliases, only the original column names for the destination table (sales_order_grid in this example). It doesn't matter whether MySQL actually supports this, because the M2 code (which generates this part of the query) doesn't.
So a query like this will work, but cannot be generated by M2:
```mysql
# Manually corrected query, confirmed working:
INSERT INTO `sales_order_grid` (`order_type_id`)
SELECT order_type_alias.order_type_id AS `order_type_id_alias`
FROM `sales_order`
         LEFT JOIN `pavingdirect_ordertypes_order_to_order_type` AS `order_type_alias`
                   ON sales_order.entity_id = order_type_alias.order_id
WHERE (sales_order.entity_id = '4384')
ON DUPLICATE KEY UPDATE order_type_id = VALUES(`order_type_id`);
```
Magento instead generates something like this, which is broken:
```mysql
INSERT INTO `sales_order_grid` (`order_type_id_alias`)
SELECT order_type_alias.order_type_id AS `order_type_id_alias`
FROM `sales_order`
         LEFT JOIN `pavingdirect_ordertypes_order_to_order_type` AS `order_type_alias`
                   ON sales_order.entity_id = order_type_alias.order_id
WHERE (sales_order.entity_id = '4384')
ON DUPLICATE KEY UPDATE order_type_id_alias = VALUES(`order_type_id_alias`);
# Column order_type_id_alias does not exist in sales_order_grid, so this query will fail with SQLSTATE[42S22]: Column not found: 1054 Unknown column 'order_type_id_alias' in 'field list' error
```

---

- sales_order_place_after
- sales_model_service_quote_submit_success

```php
$this->eventManager->dispatch('checkout_submit_all_after', ['order' => $order, 'quote' => $quote]);
$this->eventManager->dispatch('sales_model_service_quote_submit_success',['order' => $order, 'quote' => $quote]);
$this->_eventManager->dispatch('sales_order_place_after', ['order' => $this]);
$this->eventManager->dispatch('sales_order_process_relation',['object' => $object]);

```

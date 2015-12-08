```
delete from ageing_entity_step where entity_id=1;
delete from billing_process_configuration where entity_id=1;

delete from contact_map where type_id in (select id from contact_type where entity_id=1);
delete from contact_type where entity_id=1;
delete from contact_map where type_id=1 and table_id=5 and foreign_id=2;
delete from contact where id not in (select contact_id from contact_map);

delete from notification_message_line where message_section_id in (select id from notification_message_section where message_id in (select id from notification_message where entity_id=1));
delete from notification_message_section where message_id in (select id from notification_message where entity_id=1);
delete from notification_message where entity_id=1;

delete from order_period where entity_id=1;
delete from pluggable_task_parameter where task_id in (select id from pluggable_task where entity_id=1);
delete from pluggable_task where entity_id=1;
delete from role where entity_id=1;

delete from order_line where order_id in (select id from purchase_order where user_id in (select id from base_user where entity_id=1));
delete from order_process where order_id in (select id from purchase_order where user_id in (select id from base_user where entity_id=1));

delete from invoice_line where invoice_id in (select id from invoice where user_id in (select id from base_user where entity_id=1));
delete from payment_invoice where invoice_id in (select id from invoice where user_id in (select id from base_user where entity_id=1));

delete from process_run_total where process_run_id in (select id from process_run where process_id in (select id from billing_process where entity_id=1));
delete from process_run where process_id in (select id from billing_process where entity_id=1);
delete from invoice where user_id in (select id from base_user where entity_id=1);
delete from billing_process where entity_id=1;

delete from purchase_order where user_id in (select id from base_user where entity_id=1);
delete from customer where user_id in (select id from base_user where entity_id=1);

delete from user_role_map where user_id in (select id from base_user where entity_id=1);
delete from blacklist where user_id in (select id from base_user where entity_id=1);
delete from blacklist where entity_id=1;

delete from event_log where entity_id=1;
delete from partner where user_id in (select id from base_user where entity_id=1);
delete from base_user where entity_id=1;

delete from contact_field where type_id in (select id from contact_field_type where entity_id=1);
delete from contact_field_type where entity_id=1;

delete from currency_entity_map where entity_id=1;
delete from entity_delivery_method_map where entity_id=1;
delete from entity_payment_method_map where entity_id=1;

delete from item_type_map where item_id in (select id from item where entity_id=1);
delete from item_price where item_id in (select id from item where entity_id=1);
delete from item where entity_id=1;
delete from item_type where entity_id=1;

delete from order_period where entity_id=1;
delete from entity_report_map where entity_id=1;

delete from customer where user_id in ( select id from base_user where entity_id=1);
delete from base_user where entity_id=1;

delete from entity where id=1;
```
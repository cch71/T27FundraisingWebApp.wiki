App README.md Contains high level detail
This wiki is more for detailed information

# Database SQL Schema

```
CREATE TABLE mulch_orders (order_id UUID PRIMARY KEY DEFAULT gen_random_uuid(), order_owner_id STRING, cash_amount_collected DECIMAL(13, 4), check_amount_collected DECIMAL(13, 4), check_numbers STRING, amount_from_donations DECIMAL(13, 4), amount_from_purchases DECIMAL(13, 4), will_collect_money_later BOOL, total_amount_collected DECIMAL(13,4), special_instructions STRING, is_verified BOOL, last_modified_time TIMESTAMP, purchases JSONB, delivery_id INT, customer_addr1 STRING, customer_addr2 STRING, customer_neighborhood STRING, customer_email STRING, customer_phone STRING, customer_name STRING);
```
```
CREATE TABLE mulch_spreaders (order_id UUID PRIMARY KEY, spreaders JSONB);
```
```
CREATE TABLE mulch_delivery_timecards (uid STRING, delivery_id INT, last_modified_time TIMESTAMP, time_in TIME, time_out TIME, time_total TIME);
```
```
CREATE TABLE fundraiser_config (kind STRING, description STRING, last_modified_time TIMESTAMP, is_locked BOOL, products JSONB, neighborhoods JSONB, mulch_delivery_configs JSONB,  finalization_data JSONB);
```
```
CREATE TABLE neighborhoods (name STRING PRIMARY KEY, zipcode INTEGER, city STRING, dist_pt STRING);
```
```
CREATE TABLE users (id STRING, group_id STRING, name STRING, has_auth_creds BOOL);
```
```
CREATE TABLE allocation_summary (uid STRING,  bags_sold INT, bags_spread DECIMAL(13,4), delivery_minutes DECIMAL(13,4), total_donations DECIMAL(13,4), allocation_from_bags_sold DECIMAL(13,4), allocation_from_bags_spread DECIMAL(13,4), allocation_from_delivery DECIMAL(13,4), allocation_total DECIMAL(13,4));
```

~~~mermaid
C4Context
title T27 Fundraising Web System

Person(seller, "Seller", "Fundraiser Seller")
Person(admin, "Admin", "Fundraising Admin")

System_Boundary(web, "Web") {
  System(webClient, "Web Client (PWA)")
}

System_Boundary(b2, "Serverless Cloud") {
  System(awsAmplify, "AWS Amplify", "Web Client Server")
  System(awsApiGw, "AWS API Gateway")
  System(awsLambda, "AWS Lambda")
  System_Ext(keycloak, "phaseTwo (KeyCloak)", "Authentication and IAM")
  SystemDb_Ext(db, "CockroachDB (Postgresql)")
}


Rel(awsAmplify, webClient, "Publishes")
BiRel(awsLambda, awsApiGw, "Calls")
BiRel(awsApiGw, webClient, "Uses")

BiRel(admin, webClient, "Uses")
BiRel(seller, webClient, "Uses")
BiRel(webClient, keycloak, "Authenticates")
BiRel(awsLambda, db, "SQL")
BiRel(awsApiGw, keycloak, "Verifies")

~~~

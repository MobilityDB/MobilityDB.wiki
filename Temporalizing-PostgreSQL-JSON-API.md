# Temporalizing PostgreSQL JSON API

In this document we explain how we have temporalized PostgreSQL JSON API in MobilityDB. For this, we will use the [JSON Pizza](https://aiven.io/developer/postgresql-jsonb-cheatsheet) example from [Aiven](https://aiven.io/). 

## Create the tables 

We start by creating two tables, the first one is the original example using the PostgreSQL `jsonb` type, and a second one using the MobilityDB `tjsonb` type. 


```sql
DROP TABLE IF EXISTS PizzaShops;
CREATE TABLE PizzaShops(id serial, ShopData jsonb);
INSERT INTO PizzaShops (ShopData) VALUES (
'{
  "id": 778,
  "shop": "Luigis Pizza",
  "name": "Edward Olson",
  "phoneNumbers" :
    ["(935)503-3765x4154","(935)12345"],
  "address": "Unit 9398 Box 2056\nDPO AP 24022",
  "image": null,
  "pizzas": [
    {
      "pizzaName": "Salami",
      "additionalToppings": ["bacon", "hot-pepper"]
    },
    {
      "pizzaName": "Margherita",
      "additionalToppings": ["banana", "hot-pepper", "pineapple"]
    }
  ]
}');

DROP TABLE IF EXISTS TempPizzaShops;
CREATE TABLE TempPizzaShops(id serial, ShopData tjsonb);
INSERT INTO TempPizzaShops (ShopData) 
SELECT tjsonb(ShopData, timestamptz '2001-01-01')
FROM PizzaShops;
```

We discuss next various types of JSON operations from a type perspective. We give the queries on both the original table `PizzaShops` and the temporal table `TempPizzaShops` when there is an equivalent formation; otherwise we explain why the corresponding operation cannot be represented in MobilityDB type system. 

At the end of this document we list several JSONB functions that have not been temporalized. These functions deal with constructing JSONB values and with extracting items from JSONB values as a set of records. 

## Extract Queries

Extract JSON field as JSON

```sql
SELECT ShopData->'id', ShopData->'name'
FROM PizzaShops;
-- 778 | "Edward Olson"

SELECT ShopData->'id', ShopData->'name'
FROM TempPizzaShops;
-- 778@2001-01-01 00:00:00+01 | "Edward Olson"@2001-01-01 00:00:00+01
```

Extract JSON field as text

```sql
SELECT ShopData->>'id', ShopData->>'name'
FROM PizzaShops;
-- 778 | Edward Olson

SELECT ShopData->>'id', ShopData->>'name'
FROM TempPizzaShops;
-- "778"@2001-01-01 00:00:00+01 | "Edward Olson"@2001-01-01 00:00:00+01
```

Extract a JSON subpath, for example, the additional topings field from the second pizza.

```sql
SELECT ShopData #> '{pizzas, 1, additionalToppings}'
FROM PizzaShops;
-- ["banana", "hot-pepper", "pineapple"]

SELECT ShopData #> '{pizzas, 1, additionalToppings}'
FROM TempPizzaShops;
-- ["banana", "hot-pepper", "pineapple"]@2001-01-01 00:00:00+01
```

Extract an item from array, for example, the second phone number

```sql
SELECT ShopData->'phoneNumbers'->1
FROM PizzaShops;
-- "(935)12345"

SELECT ShopData->'phoneNumbers'->>1
FROM PizzaShops;
-- (935)12345

SELECT ShopData->'phoneNumbers'->1
FROM TempPizzaShops;
-- "(935)12345"@2001-01-01 00:00:00+01

SELECT ShopData->'phoneNumbers'->1
FROM TempPizzaShops;
-- "(935)12345"@2001-01-01 00:00:00+01
```

Extract path, for example, the second pizza name

```sql
SELECT jsonb_extract_path(ShopData, 'pizzas', '1', 'pizzaName')
FROM PizzaShops;
-- "Margherita"

SELECT tjsonb_extract_path(ShopData, ARRAY[text 'pizzas', '1', 'pizzaName'])
FROM TempPizzaShops;
-- "Margherita"@2001-01-01 00:00:00+01
```

## Contains Queries

JSON A contains JSON B, for example whether it contains a field with key `id` and value `778`.

```sql
SELECT ShopData @> '{"id": 778}'::jsonb
FROM PizzaShops;
-- true

SELECT ShopData @> '{"id": 778}'::jsonb
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01
```

JSON A contains Item B, for example, whether it contains a field `shop`.

```sql
SELECT ShopData ? 'shop'
FROM PizzaShops;
-- true

SELECT ShopData ? 'shop'
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01
```

JSON A contains any item in B, for example, whether it contains any of the fields `shop` and `cookies`.

```sql
SELECT ShopData ?| ARRAY['shop','cookies']
FROM PizzaShops;
-- true

SELECT ShopData ?| ARRAY['shop','cookies']
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01
```

JSON A contains all items in B, for example, whether it contains any of the fields `shop` and `cookies`.

```sql
SELECT ShopData ?& ARRAY['shop','cookies']
FROM PizzaShops;
-- false

SELECT ShopData ?& ARRAY['shop','cookies']
FROM TempPizzaShops;
-- f@2001-01-01 00:00:00+01
```

## JSON Path Queries

Does the JSON path return any item from the JSONB value, for example, whether the name of the second pizza is equal to `"Salami"`.

```sql
SELECT ShopData @? '$.pizzas[1].pizzaName == "Salami"'
FROM PizzaShops;
-- true

SELECT ShopData @? '$.pizzas[1].pizzaName == "Salami"'
FROM TempPizzaShops;
--  t@2001-01-01 00:00:00+01
```

Does the JSON path return any item from the JSONB value, for example, whether the name of any pizza is equal to `"Salami"`.

```sql
SELECT jsonb_path_exists(ShopData, '$.pizzas[*].pizzaName == "Salami"')
FROM PizzaShops;
-- true

SELECT tjsonb_path_exists(ShopData, '$.pizzas[*].pizzaName == "Salami"')
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01
```

Return all items returned by a JSON path from a JSONB value, for example all pizzas named `"Salami"`.

```sql
SELECT jsonb_path_query(ShopData, '$.pizzas[*] ? (@.pizzaName == "Salami")')
FROM PizzaShops;
-- {"pizzaName": "Salami", "additionalToppings": ["bacon", "hot-pepper"]}
```
In PostgreSQL `jsonb_path_query` is a set-returning function, which means that it returns a set of JSONB values. Since MobilityDB does not support temporal sets, this function cannot be temporalized. However, the function below allows us to express the same functionality since it returns the all items returned by a JSON path as a JSONB set, and thus the corresponding temporal function returns a temporal JSONB value.

Return all items returned by a JSON path from a JSONB value, as a JSON array, for example all pizzas named `"Salami"`.

```sql
SELECT jsonb_path_query_array(ShopData, '$.pizzas[*] ? (@.pizzaName == "Salami")')
FROM PizzaShops;
-- [{"pizzaName": "Salami", "additionalToppings": ["bacon", "hot-pepper"]}]

SELECT tjsonb_path_query_array(ShopData, jsonpath '$.pizzas[*] ? (@.pizzaName == "Salami")', jsonb '{}', true)
FROM TempPizzaShops;
-- [{"pizzaName": "Salami", "additionalToppings": ["bacon", "hot-pepper"]}]@2001-01-01 00:00:00+01
```

Return array length

```sql
SELECT jsonb_array_length(ShopData->'phoneNumbers')
FROM PizzaShops;
-- 2

SELECT tjsonb_array_length(ShopData->'phoneNumbers')
FROM TempPizzaShops;
-- 2@2001-01-01 00:00:00+01
```

## Edit

Concat JSON A and JSON B, for example, to add a `note` field.

```sql
SELECT ShopData || '{"note": "leave outside"}'
FROM PizzaShops;
-- {"id": 778,
-- "name": "Edward Olson",
-- "note": "leave outside",
-- "shop": "Luigis Pizza",...}

SELECT ShopData || jsonb '{"note": "leave outside"}'
FROM TempPizzaShops;
/*
  {
    "id": 778,
    "name": "Edward Olson",
    "note": "leave outside",
    "shop": "Luigis Pizza",
    "image": null,
    "pizzas": [
      {
        "pizzaName": "Salami", 
        "additionalToppings": ["bacon", "hot-pepper"]
      },
      {
        "pizzaName": "Margherita",
        "additionalToppings": ["banana", "hot-pepper", "pineapple"]
      }
    ],
    "address": "Unit 9398 Box 2056\nDPO AP 24022",
    "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
  }@2001-01-01 00:00:00+01 */
```

Remove items in A, for example, remove items `pizzas` and `id`.

```sql
SELECT ShopData - ARRAY['pizzas', 'id']
FROM PizzaShops;
-- {"name": "Edward Olson",
--  "shop": "Luigis Pizza",
--  "address": "Unit 9398 Box 2056\nDPO AP 24022",
--  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]}

SELECT ShopData - ARRAY['pizzas', 'id']
FROM TempPizzaShops;
/* 
  {
    "id": 778, 
    "name": "Edward Olson",
    "shop": "Luigis Pizza",
    "image": null,
    "address": "Unit 9398 Box 2056\nDPO AP 24022", 
    "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
  }@2001-01-01 00:00:00+01 
*/
```

Remove specified path, for example, remove the field `additionalToppings` from the second pizza.

```sql
SELECT ShopData #- '{pizzas, 1, additionalToppings}'
FROM PizzaShops;
/*
{
  "id": 778,
  "name": "Edward Olson",
  "shop": "Luigis Pizza",
  "pizzas": [
     {
       "pizzaName": "Salami", 
        additionalToppings": ["bacon", "hot-pepper"]
     },
     {
       pizzaName": "Margherita"
     }
  ],
  ...
}
*/

SELECT ShopData #- '{pizzas, 1, additionalToppings}'
FROM TempPizzaShops;
/*  
{
  "id": 778,
  "name": "Edward Olson",
  "shop": "Luigis Pizza",
  "image": null,
  "pizzas": [
    {
      "pizzaName": "Salami", 
      "additionalToppings": ["bacon", "hot-pepper"]
    },
    {
      "pizzaName": "Margherita",
      "additionalToppings": ["banana", "hot-pepper", "pineapple"]
    }
  ], 
  "address": "Unit 9398 Box 2056\nDPO AP 24022", 
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]}@2001-01-01 00:00:00+01 */
```

Remove item number from array, for example, remove the first phone number.

```sql
SELECT (ShopData->'phoneNumbers') - 1
FROM PizzaShops;
-- ["(935)503-3765x4154"]

SELECT (ShopData->'phoneNumbers') - 1
FROM TempPizzaShops;
--  ["(935)503-3765x4154"]@2001-01-01 00:00:00+01
```

Add/modify items, for example, change the first pizza name.

```sql
SELECT jsonb_set(ShopData->'pizzas', '{0,"pizzaName"}',
  to_jsonb('4 Stagioni'::text), false)
FROM PizzaShops;
-- [{"pizzaName": "4 Stagioni", "additionalToppings": ["bacon", "hot-pepper"]},
-- {"pizzaName": "Margherita", "additionalToppings": ["banana", "hot-pepper", "pineapple"]}]

SELECT tjsonb_set(ShopData->'pizzas', '{0,"pizzaName"}',
  to_jsonb('4 Stagioni'::text), false)
FROM TempPizzaShops;
/*
[
  {
    "pizzaName": "Salami",
    "additionalToppings": ["bacon", "hot-pepper"]
  },
  {
    "pizzaName": "Margherita",
    "additionalToppings": ["banana", "hot-pepper", "pineapple"]
  }
]@2001-01-01 00:00:00+01 */
```
Remove fields with nulls, for example, the `image` field,.

```sql
SELECT jsonb_strip_nulls(ShopData) no_nulls
FROM PizzaShops;
/*
{
  "id": 778,
  "name": "Edward Olson",
  "shop": "Luigis Pizza",
  "pizzas": [
    {
      "pizzaName": "Salami", 
      "additionalToppings": ["bacon", "hot-pepper"]
    },
    {
      "pizzaName": "Margherita",
      "additionalToppings": ["banana", "hot-pepper", "pineapple"]
    }
  ],
  "address": "Unit 9398 Box 2056\nDPO AP 24022",
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
} */

SELECT tjsonb_strip_nulls(ShopData) no_nulls
FROM TempPizzaShops;
/*
{
  "id": 778,
  "name": "Edward Olson",
  "shop": "Luigis Pizza",
  "pizzas": [
    {
      "pizzaName": "Salami",
      "additionalToppings": ["bacon", "hot-pepper"]
    },
    {
      "pizzaName": "Margherita",
      "additionalToppings": ["banana", "hot-pepper", "pineapple"]
    }
  ],
  "address": "Unit 9398 Box 2056\nDPO AP 24022",
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
}@2001-01-01 00:00:00+01 */
```

Insert items, for example, add first phone number.

```sql
SELECT jsonb_insert(ShopData, '{"phoneNumbers",0}',
  to_jsonb('12345'::text), false) as add_first_phone_number
FROM PizzaShops;
/*
  {"id": 778, "name": "Edward Olson", "shop": "Luigis Pizza",...,
   "phoneNumbers": ["12345", "(935)503-3765x4154", "(935)12345"]}
*/

SELECT tjsonb_insert(ShopData, '{"phoneNumbers",0}',
  to_jsonb('12345'::text), false) as add_first_phone_number
FROM TempPizzaShops;
/*
{
  "id": 778,
  "name": "Edward Olson",
  "shop": "Luigis Pizza", 
  "image": null, 
  "pizzas": [
    {
      "pizzaName": "Salami", 
      "additionalToppings": ["bacon", "hot-pepper"]
    },
    {
      "pizzaName": "Margherita",
      "additionalToppings": ["banana", "hot-pepper", "pineapple"]
    }
  ],
  "address": "Unit 9398 Box 2056\nDPO AP 24022",
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]}@2001-01-01 00:00:00+01 */
```

## Other Functions

Prettify

```sql
SELECT jsonb_pretty(ShopData->'pizzas')
FROM PizzaShops;
/*
 [                                 +
     {                             +
         "pizzaName": "Salami",    +
         "additionalToppings": [   +
             "bacon",              +
             "hot-pepper"          +
         ]                         +
     },                            +
     {                             +
         "pizzaName": "Margherita",+
         "additionalToppings": [   +
             "banana",             +
             "hot-pepper",         +
             "pineapple"           +
         ]                         +
     }                             +
 ]
*/

SELECT tjsonb_pretty(ShopData->'pizzas')
FROM TempPizzaShops;
/*
 "[                                +
     {                             +
         "pizzaName": "Salami",    +
         "additionalToppings": [   +
             "bacon",              +
             "hot-pepper"          +
         ]                         +
     },                            +
     {                             +
         "pizzaName": "Margherita",+
         "additionalToppings": [   +
             "banana",             +
             "hot-pepper",         +
             "pineapple"           +
         ]                         +
     }                             +
 ]"@2001-01-01 00:00:00+01
*/
```

# JSONB functions that have not corresponding temporal versions

## Create JSON Objects

Convert item/row to JSON

```sql
SELECT to_jsonb(row(33, 'the pizza is in the oven'::text));
-- {"f1": 33, "f2": "the pizza is in the oven"}
```

Create heterogeneously-typed JSON array

```sql
SELECT jsonb_build_array(1, 4, 'banana', 'pizza');
-- [1, 4, "banana", "pizza"]
```
Build JSON object from list of items

```sql
SELECT jsonb_build_object('name', 'francesco',
  'pizzas', ARRAY['Margherita','Diavola']);
-- {"name": "francesco", "pizzas": ["Margherita","Diavola"]}
```

Convert array to JSON array

```sql
SELECT array_to_json(ARRAY['banana', 'hot-pepper', 'pineapple']);
-- ["banana","hot-pepper","pineapple"]
```

Build JSON object from text array

```sql
SELECT jsonb_object('{{name, francesco}, {pizza, "Margherita"}}');
-- {"name": "francesco", "pizza": "Margherita"}
```

Build JSON object from key and value arrays

```sql
SELECT jsonb_object('{name, pizza}', '{francesco, Margherita}');
-- {"name": "francesco", "pizza": "Margherita"}
```

## Parse Arrays

Convert array elements to JSON rows

```sql
SELECT p.*
FROM PizzaShops CROSS JOIN LATERAL
  jsonb_array_elements(ShopData->'phoneNumbers') p;
-- "(935)503-3765x4154"
-- "(935)12345"
```

Convert array elements to text rows

```sql
SELECT p.*
FROM PizzaShops CROSS JOIN LATERAL
  jsonb_array_elements_text(ShopData->'phoneNumbers') p;
-- (935)503-3765x4154
-- (935)12345
```

## Parse Keys

Return key/values as JSON rows

```sql
SELECT p.*
FROM PizzaShops CROSS JOIN LATERAL jsonb_each(ShopData) p;
-- id | 778
-- name | "Edward Olson"
-- shop | "Luigis Pizza"
-- pizzas | [{"pizzaName": "Salami", "additionalToppings": ["bacon", "hot-pepper"]}, ...]
-- address | "Unit 9398 Box 2056\nDPO AP 24022"
-- phoneNumbers | ["(935)503-3765x4154", "(935)12345"]
```

Return key/values as text rows

```sql
SELECT p.*
FROM PizzaShops CROSS JOIN LATERAL jsonb_each_text(ShopData) p;
-- id | 778
-- name | Edward Olson
-- shop | Luigis Pizza
-- pizzas | [{"pizzaName": "Salami", "additionalToppings": ["bacon", "hot-pepper"]}, ...]
-- address | Unit 9398 Box 2056
--         | DPO AP 24022
-- phoneNumbers | ["(935)503-3765x4154", "(935)12345"]
```

Extract all keys

```sql
SELECT jsonb_object_keys(ShopData)
FROM PizzaShops;
-- id
-- name
-- shop
-- pizzas
-- address
-- phoneNumbers
```

## Tabulate

Extract to record based on type

```sql
CREATE TYPE pizzaOrder AS (id int, name text, address text);
SELECT p.*
FROM PizzaShops CROSS JOIN LATERAL
jsonb_populate_record(null::pizzaOrder, ShopData) p;
-- 778 | Edward Olson | Unit 9398 Box 2056+
--     |              | DPO AP 24022
```

Extract to recordset based on type

```sql
CREATE TYPE pizza AS ("pizzaName" text, "additionalToppings" text[]);
SELECT p.*
FROM PizzaShops CROSS JOIN LATERAL
  jsonb_populate_recordset(null::pizza, ShopData->'pizzas') p;
-- Salami     | {bacon, hot-pepper}
-- Margherita | {banana, hot-pepper, pineapple}
```

Extract to record declaring columns

```sql
SELECT p.*
FROM PizzaShops CROSS JOIN LATERAL jsonb_to_record(ShopData)
  AS p(id int, "phoneNumbers" text[]);
-- 778 | {(935)503-3765x4154,(935)12345}
```

Extract to recordset declaring columns

```sql
SELECT p.*
FROM PizzaShops CROSS JOIN LATERAL jsonb_to_recordset(ShopData->'pizzas')
  AS p("pizzaName" text, "additionalToppings" text[]);
-- Salami     | {bacon, hot-pepper}
-- Margherita | {banana, hot-pepper, pineapple}
```

## Other Functions

Get item type

```sql
SELECT jsonb_typeof(ShopData->'id') type_id,
  jsonb_typeof(ShopData->'name') type_name
FROM PizzaShops;
-- number | string
```


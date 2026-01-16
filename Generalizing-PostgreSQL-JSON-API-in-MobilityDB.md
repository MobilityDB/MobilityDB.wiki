# Generalizing PostgreSQL JSON API

In this document we explain how we have generalized PostgreSQL JSON API in MobilityDB for the types `tjsonb` and `jsonbset` types, which represent, respectively, temporal JSONB values and sets of JSONB values. We generalized the [JSON functions and operators](https://www.postgresql.org/docs/current/functions-json.html) whose result can be represented in the MobilityDB type system. The functions that have not been temporalized deal with constructing JSONB values and with extracting items from JSONB values as a set of records. 

To illustrate this, we will use the [JSON Pizza](https://aiven.io/developer/postgresql-jsonb-cheatsheet) example from [Aiven](https://aiven.io/).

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

INSERT INTO PizzaShops (ShopData) VALUES (
'{
  "id": 666,
  "shop": "Super Mario Pizza",
  "name": "Rosalina Rossi",
  "phoneNumbers" :
    ["(935)503-123456789","(935)987654"],
  "address": "3500 NE 25th St Fort Lauderdale FL 33305-1902",
  "image": null,
  "pizzas": [
    {
      "pizzaName": "Regina",
      "additionalToppings": ["olive", "red-onions"]
    },
    {
      "pizzaName": "Capri",
      "additionalToppings": ["spinach", "ricotta"]
    }
  ]
}');

DROP TABLE IF EXISTS AllPizzaShops;
CREATE TABLE AllPizzaShops(id serial, ShopData jsonbset);
INSERT INTO AllPizzaShops (ShopData) 
SELECT set(array_agg(ShopData))
FROM PizzaShops;
```

We discuss next various types of JSON operations from a type perspective. We give the queries on the original table `PizzaShops` and both tables `TempPizzaShops` and `AllPizzaShops`. 

## Extract Queries

Extract JSON field as JSON

```sql
SELECT ShopData->'id', ShopData->'name'
FROM PizzaShops;
-- 778 | "Edward Olson"

SELECT ShopData->'id', ShopData->'name'
FROM TempPizzaShops;
-- 778@2001-01-01 00:00:00+01 | "Edward Olson"@2001-01-01 00:00:00+01

SELECT ShopData->'id', ShopData->'name'
FROM AllPizzaShops;
-- {778, 666} | {"\"Rosalina Rossi\"", "\"Edward Olson\""}
```

Extract JSON field as text

```sql
SELECT ShopData->>'id', ShopData->>'name'
FROM PizzaShops;
-- 778 | Edward Olson

SELECT ShopData->>'id', ShopData->>'name'
FROM TempPizzaShops;
-- "778"@2001-01-01 00:00:00+01 | "Edward Olson"@2001-01-01 00:00:00+01

SELECT ShopData->>'id', ShopData->>'name'
FROM AllPizzaShops;
--  {666, 778} | {"Edward Olson", "Rosalina Rossi"}
```

Extract a JSON subpath, for example, the additional topings field from the second pizza.

```sql
SELECT ShopData #> '{pizzas, 1, additionalToppings}'
FROM PizzaShops;
-- ["banana", "hot-pepper", "pineapple"]

SELECT ShopData #> '{pizzas, 1, additionalToppings}'
FROM TempPizzaShops;
-- ["banana", "hot-pepper", "pineapple"]@2001-01-01 00:00:00+01

SELECT ShopData #> '{pizzas, 1, additionalToppings}'
FROM AllPizzaShops;
-- {"[\"banana\", \"hot-pepper\", \"pineapple\"]", "[\"spinach\", \"ricotta\"]"}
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

SELECT ShopData->'phoneNumbers'->>1
FROM TempPizzaShops;
-- "(935)12345"@2001-01-01 00:00:00+01

SELECT ShopData->'phoneNumbers'->1
FROM AllPizzaShops;
--  {"\"(935)987654\"", "\"(935)12345\""}

SELECT ShopData->'phoneNumbers'->>1
FROM AllPizzaShops;
--  {(935)12345, (935)987654}
```

Extract path, for example, the second pizza name

```sql
SELECT jsonb_extract_path(ShopData, 'pizzas', '1', 'pizzaName')
FROM PizzaShops;
-- "Margherita"

SELECT tjsonb_extract_path(ShopData, ARRAY[text 'pizzas', '1', 'pizzaName'])
FROM TempPizzaShops;
-- "Margherita"@2001-01-01 00:00:00+01

SELECT jsonbset_extract_path(ShopData, ARRAY[text 'pizzas', '1', 'pizzaName'])
FROM AllPizzaShops;
-- {"\"Margherita\"", "\"Capri\""}
```

## Contains Queries

JSON A contains JSON B, for example whether it contains a field with key `id` and value `778`.

```sql
SELECT ShopData @> '{"id": 778}'::jsonb
FROM PizzaShops;
-- t

SELECT ShopData @> '{"id": 778}'::jsonb
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01

SELECT ShopData @> '{"id": 778}'::jsonb
FROM AllPizzaShops;
-- TODO
```

JSON A contains Item B, for example, whether it contains a field `shop`.

```sql
SELECT ShopData ? 'shop'
FROM PizzaShops;
-- t

SELECT ShopData ? 'shop'
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01

SELECT ShopData ? 'shop'
FROM AllPizzaShops;
-- TODO
```

JSON A contains any item in B, for example, whether it contains any of the fields `shop` and `cookies`.

```sql
SELECT ShopData ?| ARRAY['shop','cookies']
FROM PizzaShops;
-- t

SELECT ShopData ?| ARRAY['shop','cookies']
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01

SELECT ShopData ?| ARRAY['shop','cookies']
FROM AllPizzaShops;
-- TODO
```

JSON A contains all items in B, for example, whether it contains any of the fields `shop` and `cookies`.

```sql
SELECT ShopData ?& ARRAY['shop','cookies']
FROM PizzaShops;
-- f

SELECT ShopData ?& ARRAY['shop','cookies']
FROM TempPizzaShops;
-- f@2001-01-01 00:00:00+01

SELECT ShopData ?& ARRAY['shop','cookies']
FROM AllPizzaShops;
-- TODO
```

## JSON Path Queries

Does the JSON path return any item from the JSONB value, for example, whether the name of the first pizza is equal to `"Salami"`.

```sql
SELECT ShopData @? '$.pizzas[0].pizzaName ? (@ == "Salami")'
FROM PizzaShops;
-- t

SELECT ShopData @? '$.pizzas[0].pizzaName ? (@ == "Salami")'
FROM TempPizzaShops;
--  t@2001-01-01 00:00:00+01

SELECT ShopData @? '$.pizzas[0].pizzaName ? (@ == "Salami")'
FROM AllPizzaShops;
-- TODO
```

Does the JSON path return any item from the JSONB value, for example, whether the name of any pizza is equal to `"Margherita"`.

```sql
SELECT jsonb_path_exists(ShopData, '$.pizzas[*].pizzaName ? (@ == "Margherita")')
FROM PizzaShops;
-- t

SELECT tjsonb_path_exists(ShopData, '$.pizzas[*].pizzaName ? (@ == "Margherita")')
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01

SELECT jsonbset_path_exists(ShopData, '$.pizzas[*].pizzaName ? (@ == "Margherita")')
FROM AllPizzaShops;
-- TODO
```
Return the result of a JSON path predicate check for the JSON value, for example, whether the name of the first pizza is equal to `"Salami"`.

```sql
SELECT ShopData @@ '$.pizzas[0].pizzaName == "Salami"'
FROM PizzaShops;
-- t

SELECT ShopData @@ '$.pizzas[0].pizzaName == "Salami"'
FROM TempPizzaShops;
--  t@2001-01-01 00:00:00+01

SELECT ShopData @@ '$.pizzas[0].pizzaName == "Salami"'
FROM AllPizzaShops;
-- TODO
```

Does the JSON path return any item from the JSONB value, for example, whether the name of any pizza is equal to `"Margherita"`.

```sql
SELECT jsonb_path_match(ShopData, '$.pizzas[*].pizzaName == "Margherita"')
FROM PizzaShops;
-- t

SELECT tjsonb_path_match(ShopData, '$.pizzas[*].pizzaName == "Margherita"')
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01

SELECT jsonbset_path_match(ShopData, '$.pizzas[*].pizzaName == "Margherita"')
FROM AllPizzaShops;
-- TODO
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

SELECT jsonbset_path_query_array(ShopData, jsonpath '$.pizzas[*] ? (@.pizzaName == "Salami")', jsonb '{}', true)
FROM AllPizzaShops;
--  {"[{\"pizzaName\": \"Salami\", \"additionalToppings\": [\"bacon\", \"hot-pepper\"]}]", []}
```

Return array length

```sql
SELECT jsonb_array_length(ShopData->'phoneNumbers')
FROM PizzaShops;
-- 2

SELECT tjsonb_array_length(ShopData->'phoneNumbers')
FROM TempPizzaShops;
-- 2@2001-01-01 00:00:00+01

SELECT jsonbset_array_length(ShopData->'phoneNumbers')
FROM AllPizzaShops;
-- TODO
```

## Edit

Concat JSON A and JSON B, for example, to add a `note` field.

```sql
SELECT ShopData || '{"note": "leave outside"}'
FROM PizzaShops;
/*
{
  "id": 778,
  "name": "Edward Olson",
  "note": "leave outside",
  "shop": "Luigis Pizza",
  "image": null, 
  "pizzas": ...,
  "address": "Unit 9398 Box 2056\nDPO AP 24022", 
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
  } */

SELECT ShopData || jsonb '{"note": "leave outside"}'
FROM TempPizzaShops;
/*
  {
    "id": 778,
    "name": "Edward Olson",
    "note": "leave outside",
    "shop": "Luigis Pizza",
    "image": null,
    "pizzas": ...,
    "address": "Unit 9398 Box 2056\nDPO AP 24022",
    "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
  }@2001-01-01 00:00:00+01 */

SELECT ShopData || jsonb '{"note": "leave outside"}'
FROM AllPizzaShops;
{
  "{
    \"id\": 778, 
    \"name\": \"Edward Olson\", 
    \"note\": \"leave outside\", 
    \"shop\": \"Luigis Pizza\", \"image\": null, 
    \"pizzas\": ..., 
    \"address\": \"Unit 9398 Box 2056\\nDPO AP 24022\", 
    \"phoneNumbers\": [\"(935)503-3765x4154\", \"(935)12345\"]
  }",
  "{
    \"id\": 666, \"name\": \"Rosalina Rossi\", 
    \"note\": \"leave outside\",
    \"shop\": \"Super Mario Pizza\", 
    \"image\": null, 
    \"pizzas\": ..., 
    \"address\": \"3500 NE 25th St Fort Lauderdale FL 33305-1902\", 
    \"phoneNumbers\": [\"(935)503-123456789\", 
    \"(935)987654\"]
  }"
}
```

Remove items in A, for example, remove items `pizzas` and `id`.

```sql
SELECT ShopData - ARRAY['pizzas', 'id']
FROM PizzaShops;
/*
{
  "name": "Edward Olson",
  "shop": "Luigis Pizza",
  "image": null,
  "address": "Unit 9398 Box 2056\nDPO AP 24022",
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
} */

SELECT ShopData - ARRAY['pizzas', 'id']
FROM TempPizzaShops;
/* 
{
  "name": "Edward Olson",
  "shop": "Luigis Pizza",
  "image": null,
  "address": "Unit 9398 Box 2056\nDPO AP 24022", 
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
}@2001-01-01 00:00:00+01 */




SELECT ShopData - ARRAY['pizzas', 'id']
FROM AllPizzaShops;
/* 
{
  "{
    \"name\": \"Rosalina Rossi\",
    \"shop\": \"Super Mario Pizza\", 
    \"image\": null, 
    \"address\": \"3500 NE 25th St Fort Lauderdale FL 33305-1902\", 
    \"phoneNumbers\": [\"(935)503-123456789\", \"(935)987654\"]
  }",
  "{
    \"name\": \"Edward Olson\",
    \"shop\": \"Luigis Pizza\", 
    \"image\": null, 
    \"address\": \"Unit 9398 Box 2056\\nDPO AP 24022\",
    \"phoneNumbers\": [\"(935)503-3765x4154\", \"(935)12345\"]
  }"
}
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
  "address": "Unit 9398 Box 2056\nDPO AP 24022",
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
} */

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
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
}@2001-01-01 00:00:00+01 */

SELECT ShopData #- '{pizzas, 1, additionalToppings}'
FROM AllPizzaShops;
/*  
{
  "{
    \"id\": 778, 
    \"name\": \"Edward Olson\", 
    \"shop\": \"Luigis Pizza\", 
    \"image\": null, 
    \"pizzas\": [
      {
        \"pizzaName\": \"Salami\", 
        \"additionalToppings\": [\"bacon\", \"hot-pepper\"]
      },
      {
        \"pizzaName\": \"Margherita\",
        \"additionalToppings\": [\"banana\", \"hot-pepper\", \"pineapple\"]
      }
    ], 
    \"address\": \"Unit 9398 Box 2056\\nDPO AP 24022\", 
    \"phoneNumbers\": [\"(935)503-3765x4154\", \"(935)12345\"]
  }",
  "{
      \"id\": 666,
      \"name\": \"Rosalina Rossi\",
      \"shop\": \"Super Mario Pizza\",
      \"image\": null, 
      \"pizzas\": [
        {
          \"pizzaName\": \"Regina\",
          \"additionalToppings\": [\"olive\", \"red-onions\"]
        },
        {
          \"pizzaName\": \"Capri\",
          \"additionalToppings\": [\"spinach\", \"ricotta\"]
        }
      ],
      \"address\": \"3500 NE 25th St Fort Lauderdale FL 33305-1902\", 
      \"phoneNumbers\": [\"(935)503-123456789\", \"(935)987654\"]}"
} */
```

Remove item number from array, for example, remove the first phone number.

```sql
SELECT (ShopData->'phoneNumbers') - 1
FROM PizzaShops;
-- ["(935)503-3765x4154"]

SELECT (ShopData->'phoneNumbers') - 1
FROM TempPizzaShops;
--  ["(935)503-3765x4154"]@2001-01-01 00:00:00+01

SELECT (ShopData->'phoneNumbers') - 1
FROM AllPizzaShops;
-- {"[\"(935)503-3765x4154\"]", "[\"(935)503-123456789\"]"}
```

Add/modify items, for example, change the first pizza name.

```sql
SELECT jsonb_set(ShopData->'pizzas', '{0,"pizzaName"}',
  to_jsonb('4 Stagioni'::text), false)
FROM PizzaShops;
/*
[
  {
    "pizzaName": "4 Stagioni",
    "additionalToppings": ["bacon", "hot-pepper"]
  },
  {
    "pizzaName": "Margherita", 
    additionalToppings": ["banana", "hot-pepper", "pineapple"]
  }
] */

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

SELECT tjsonb_set(ShopData->'pizzas', '{0,"pizzaName"}',
  to_jsonb('4 Stagioni'::text), false)
FROM AllPizzaShops;
/*
{
  "[
    {
      \"pizzaName\": \"Salami\",
      \"additionalToppings\": [\"bacon\", \"hot-pepper\"]
    },
    {
      \"pizzaName\": \"Margherita\",
      \"additionalToppings\": [\"banana\", \"hot-pepper\", \"pineapple\"]
    }
  ]",
  "[
    {
      \"pizzaName\": \"Regina\",
      \"additionalToppings\": [\"olive\", \"red-onions\"]
    },
    {
      \"pizzaName\": \"Capri\",
      \"additionalToppings\": [\"spinach\", \"ricotta\"]
    }
  ]"
}
*/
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


SELECT jsonbset_strip_nulls(ShopData) no_nulls
FROM AllPizzaShops;
/*
{
  "{
    \"id\": 778,
    \"name\": \"Edward Olson\",
    \"shop\": \"Luigis Pizza\", 
    \"pizzas\": ...,
    \"address\": \"Unit 9398 Box 2056\\nDPO AP 24022\",
    \"phoneNumbers\": [\"(935)503-3765x4154\", \"(935)12345\"]
  }",
  "{
    \"id\": 666,
    \"name\": \"Rosalina Rossi\",
    \"shop\": \"Super Mario Pizza\",
    \"pizzas\": ...,
    \"address\": \"3500 NE 25th St Fort Lauderdale FL 33305-1902\",
    \"phoneNumbers\": [\"(935)503-123456789\", \"(935)987654\"]
  }"
}
*/
```

Insert items, for example, add first phone number.

```sql
SELECT jsonb_insert(ShopData, '{"phoneNumbers",0}',
  to_jsonb('12345'::text), false) AS add_first_phone_number
FROM PizzaShops;
/*
{
  "id": 778,
  "name": "Edward Olson",
  "shop": "Luigis Pizza",
  "image": null,
  "pizzas": ...,
  "address": "Unit 9398 Box 2056\nDPO AP 24022",
  "phoneNumbers": ["12345", "(935)503-3765x4154", "(935)12345"]
} */

SELECT tjsonb_insert(ShopData, '{"phoneNumbers",0}',
  to_jsonb('12345'::text), false) AS add_first_phone_number
FROM TempPizzaShops;
/*
{
  "id": 778,
  "name": "Edward Olson",
  "shop": "Luigis Pizza", 
  "image": null, 
  "pizzas": ...,
  "address": "Unit 9398 Box 2056\nDPO AP 24022",
  "phoneNumbers": ["(935)503-3765x4154", "(935)12345"]
}@2001-01-01 00:00:00+01 */


SELECT jsonbset_insert(ShopData, '{"phoneNumbers",0}',
  to_jsonb('12345'::text), false) AS add_first_phone_number
FROM AllPizzaShops;
/*
{
  "{\"id\": 778,
    \"name\": \"Edward Olson\",
    \"shop\": \"Luigis Pizza\",
    \"image\": null,
    \"pizzas\": ...,
    \"address\": \"Unit 9398 Box 2056\\nDPO AP 24022\",
    \"phoneNumbers\": [\"(935)503-3765x4154\", \"(935)12345\"]
  }",
  "{
    \"id\": 666,
    \"name\": \"Rosalina Rossi\",
    \"shop\": \"Super Mario Pizza\",
    \"image\": null,
    \"pizzas\": ..., 
    \"address\": \"3500 NE 25th St Fort Lauderdale FL 33305-1902\",
    \"phoneNumbers\": [\"(935)503-123456789\", \"(935)987654\"]
  }"
}
*/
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
 ] */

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
 ]"@2001-01-01 00:00:00+01 */

SELECT jsonbset_pretty(ShopData->'pizzas')
FROM AllPizzaShops;
/*
 {"[                                   +
     {                                 +
         \"pizzaName\": \"Regina\",    +
         \"additionalToppings\": [     +
             \"olive\",                +
             \"red-onions\"            +
         ]                             +
     },                                +
     {                                 +
         \"pizzaName\": \"Capri\",     +
         \"additionalToppings\": [     +
             \"spinach\",              +
             \"ricotta\"               +
         ]                             +
     }                                 +
 ]", "[                                +
     {                                 +
         \"pizzaName\": \"Salami\",    +
         \"additionalToppings\": [     +
             \"bacon\",                +
             \"hot-pepper\"            +
         ]                             +
     },                                +
     {                                 +
         \"pizzaName\": \"Margherita\",+
         \"additionalToppings\": [     +
             \"banana\",               +
             \"hot-pepper\",           +
             \"pineapple\"             +
         ]                             +
     }                                 +
 ]"}
*/
```


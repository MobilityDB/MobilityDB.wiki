# Generalizing PostgreSQL JSON Types

In this document, we explain how we generalized PostgreSQL [JSON functions and operators](https://www.postgresql.org/docs/current/functions-json.html) for the MobilityDB types `jsonbset` and `tjsonb`, which represent, respectively, sets of JSONB values and temporal JSONB values. We generalized those operations whose result can be represented in the MobilityDB type system. The functions that have not been generalized deal with constructing JSONB values and with extracting items from JSONB values as a set of records. Notice also that JSON functions that return `true` cannot be generalized to type `jsonbset` because the result would be of type boolean set, which is no meaningful.

## Function names

A generalized function keeps the word sequence of the PostgreSQL function it lifts and spells it in camelCase, which is how the MobilityDB SQL API names functions. The leading token is the MobilityDB type, so `jsonb_extract_path` becomes `jsonbsetExtractPath` for a set of JSONB values and `tjsonbExtractPath` for a temporal JSONB value, and `jsonb_object_field_text` becomes `jsonbsetObjectFieldText` and `tjsonbObjectFieldText`. The type token stays in the name because three members of the family — `set`, `insert` and `delete` — are reserved words without it. The PostgreSQL operators (`->`, `->>`, `#>`, `#>>`, `@>`, `?`, `?|`, `?&`, `||`, `-`, `#-`) apply to the MobilityDB types under their own symbols, so a query that uses them reads the same over `jsonb`, `jsonbset` and `tjsonb`.

The same convention applies to every family that lifts an external API: the h3-pg function `h3_cell_to_parent` is `th3CellToParent` over a temporal H3 cell index, and the OGC GeoPose conversion is `poseFromGeoPose`.

To illustrate this, we will use the [JSON Pizza](https://aiven.io/developer/postgresql-jsonb-cheatsheet) example from [Aiven](https://aiven.io/).

## Create the tables 

We start by creating three tables, the first one is the original JSON Pizza example using the `jsonb` type, and the other ones using, respectively, the `jsonbset` and `tjsonb` types. 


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
      "pizzaName": "Capri"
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

SELECT tjsonbExtractPath(ShopData, ARRAY[text 'pizzas', '1', 'pizzaName'])
FROM TempPizzaShops;
-- "Margherita"@2001-01-01 00:00:00+01

SELECT jsonbsetExtractPath(ShopData, ARRAY[text 'pizzas', '1', 'pizzaName'])
FROM AllPizzaShops;
-- {"\"Margherita\"", "\"Capri\""}
```

## Contains Queries

As stated above, these functions are not available for the type `jsonbset`.

JSON A contains JSON B, for example whether it contains a field with key `id` and value `778`.

```sql
SELECT ShopData @> '{"id": 778}'::jsonb
FROM PizzaShops;
-- t

SELECT ShopData @> '{"id": 778}'::jsonb
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01
```

JSON A contains Item B, for example, whether it contains a field `shop`.

```sql
SELECT ShopData ? 'shop'
FROM PizzaShops;
-- t

SELECT ShopData ? 'shop'
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01
```

JSON A contains any item in B, for example, whether it contains any of the fields `shop` and `cookies`.

```sql
SELECT ShopData ?| ARRAY['shop','cookies']
FROM PizzaShops;
-- t

SELECT ShopData ?| ARRAY['shop','cookies']
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01
```

JSON A contains all items in B, for example, whether it contains any of the fields `shop` and `cookies`.

```sql
SELECT ShopData ?& ARRAY['shop','cookies']
FROM PizzaShops;
-- f

SELECT ShopData ?& ARRAY['shop','cookies']
FROM TempPizzaShops;
-- f@2001-01-01 00:00:00+01
```

## JSON Path Queries

As stated above, the functions below derived from PostgreSQL functions that return a `boolean` are not available for the type `jsonbset`.

Does the JSON path return any item from the JSONB value, for example, whether the name of the first pizza is equal to `"Salami"`.

```sql
SELECT ShopData @? '$.pizzas[0].pizzaName ? (@ == "Salami")'
FROM PizzaShops;
-- t

SELECT ShopData @? '$.pizzas[0].pizzaName ? (@ == "Salami")'
FROM TempPizzaShops;
--  t@2001-01-01 00:00:00+01
```

Does the JSON path return any item from the JSONB value, for example, whether the name of any pizza is equal to `"Margherita"`.

```sql
SELECT jsonb_path_exists(ShopData, '$.pizzas[*].pizzaName ? (@ == "Margherita")')
FROM PizzaShops;
-- t

SELECT tjsonbPathExists(ShopData, '$.pizzas[*].pizzaName ? (@ == "Margherita")')
FROM TempPizzaShops;
-- t@2001-01-01 00:00:00+01
```
Return the result of a JSON path predicate check for the JSON value, for example, whether the name of the first pizza is equal to `"Salami"`.

```sql
SELECT ShopData @@ '$.pizzas[0].pizzaName == "Salami"'
FROM PizzaShops;
-- t

SELECT ShopData @@ '$.pizzas[0].pizzaName == "Salami"'
FROM TempPizzaShops;
--  t@2001-01-01 00:00:00+01
```

Does the JSON path return any item from the JSONB value, for example, whether the name of any pizza is equal to `"Margherita"`.

```sql
SELECT jsonb_path_match(ShopData, '$.pizzas[*].pizzaName == "Margherita"')
FROM PizzaShops;
-- t

SELECT tjsonbPathMatch(ShopData, '$.pizzas[*].pizzaName == "Margherita"')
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

SELECT tjsonbPathQueryArray(ShopData, jsonpath '$.pizzas[*] ? (@.pizzaName == "Salami")', jsonb '{}', true)
FROM TempPizzaShops;
-- [{"pizzaName": "Salami", "additionalToppings": ["bacon", "hot-pepper"]}]@2001-01-01 00:00:00+01

SELECT jsonbsetPathQueryArray(ShopData, jsonpath '$.pizzas[*] ? (@.pizzaName == "Salami")', jsonb '{}', true)
FROM AllPizzaShops;
--  {"[{\"pizzaName\": \"Salami\", \"additionalToppings\": [\"bacon\", \"hot-pepper\"]}]", []}
```

Return array length

```sql
SELECT jsonb_array_length(ShopData->'phoneNumbers')
FROM PizzaShops;
-- 2

SELECT tjsonbArrayLength(ShopData->'phoneNumbers')
FROM TempPizzaShops;
-- 2@2001-01-01 00:00:00+01

SELECT jsonbsetArrayLength(ShopData->'phoneNumbers')
FROM AllPizzaShops;
-- {2}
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
      "pizzaName": "Margherita"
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
        \"pizzaName\": \"Margherita\"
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
          \"pizzaName\": \"Capri\"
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

SELECT tjsonbSet(ShopData->'pizzas', '{0,"pizzaName"}',
  to_jsonb('4 Stagioni'::text), false)
FROM TempPizzaShops;
/*
[
  {
    "pizzaName": "4 Stagioni",
    "additionalToppings": ["bacon", "hot-pepper"]
  },
  {
    "pizzaName": "Margherita",
    "additionalToppings": ["banana", "hot-pepper", "pineapple"]
  }
]@2001-01-01 00:00:00+01 */

SELECT jsonbsetSet(ShopData->'pizzas', '{0,"pizzaName"}',
  to_jsonb('4 Stagioni'::text), false)
FROM AllPizzaShops;
/*
{
  "[
    {
      \"pizzaName\": \"4 Stagioni\",
      \"additionalToppings\": [\"bacon\", \"hot-pepper\"]
    },
    {
      \"pizzaName\": \"Margherita\",
      \"additionalToppings\": [\"banana\", \"hot-pepper\", \"pineapple\"]
    }
  ]",
  "[
    {
      \"pizzaName\": \"4 Stagioni\",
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

SELECT tjsonbStripNulls(ShopData) no_nulls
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


SELECT jsonbsetStripNulls(ShopData) no_nulls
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

SELECT tjsonbInsert(ShopData, '{"phoneNumbers",0}',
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


SELECT jsonbsetInsert(ShopData, '{"phoneNumbers",0}',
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

SELECT tjsonbPretty(ShopData->'pizzas')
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

SELECT jsonbsetPretty(ShopData->'pizzas')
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


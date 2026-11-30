# API Routes

## Base URL

```text
{BASE_URL}/api
```

## Authentication

NOTE: This is to be reviewed.

- Authentication type: Bearer token
- Header: `Authorization: Bearer {ACCESS_TOKEN}`

## Category

**/categories**  

| Method | Route | Description |
| --- | --- | --- |
| GET | /categories | Get a list of categories |
| GET | /categories/{id} | Get a category by ID |
| POST | /categories | Create a new category |
| PATCH | /categories/{id} | Update a category by ID |
| DELETE | /categories/{id} | Delete a category by ID |

## Item

**/items**  

| Method | Route | Description |
| --- | --- | --- |
| GET | /items | Get a list of items |
| GET | /items/{id} | Get an item by ID |
| GET | /items/category/{categoryId} | Get items by category ID |
| POST | /items | Create a new item |
| PATCH | /items/{id} | Update an item by ID |
| DELETE | /items/{id} | Delete an item by ID |

## InventoryLog

**/inventory-logs**  

| Method | Route | Description |
| --- | --- | --- |
| GET | /inventory-logs | Get a list of inventory logs |
| GET | /inventory-logs/{id} | Get an inventory log by ID |
| POST | /inventory-logs | Create a new inventory log |

## Sale

**/sales**  

| Method | Route | Description |
| --- | --- | --- |
| GET | /sales | Get a list of sales |
| GET | /sales/{id} | Get a sale by ID |
| POST | /sales | Create a new sale |
| PATCH | /sales/{id} | Update a sale by ID |
| DELETE | /sales/{id} | Delete a sale by ID |

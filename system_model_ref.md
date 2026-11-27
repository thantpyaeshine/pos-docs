# System Data & Entity Model

This document describes the POS system's conceptual data model based on the supplied entity-relationship diagram (ERD). It covers the entities, their responsibilities, and the relationships shown in the diagram.

The ERD shows entity names and relationship cardinalities, but does not show columns, primary-key names, data types, or status values. Those implementation details are intentionally left unspecified here.

## Model Overview

The model is organized into these functional areas:

| Area | Entities |
| --- | --- |
| Authentication and authorization | `User`, `Role`, `Role_Permission`, `Permission` |
| Core records | `Customer`, `Item`, `Category`, `Supplier` |
| Sales | `Sale_Order`, `Sale_Item`, `Sale_Payment` |
| Purchasing | `Purchase_Order`, `Purchase_Item`, `Purchase_Payment` |
| Customer and supplier finance | `Customer_Payment` (shown twice in the ERD; see [ERD clarification](#erd-clarification)) |
| Audit and history | `Customer_Log`, `Sale_Log`, `Item_Log`, `Category_Log`, `Purchase_Log`, `Supplier_Log` |

`Sale_Item` and `Purchase_Item` are transaction-line entities: they connect an order to an item and represent the item-level detail of a transaction. `Role_Permission` similarly connects roles and permissions.

## Entity Descriptions

### Authentication and Authorization

| Entity | Responsibility |
| --- | --- |
| `User` | A person with access to the POS system who performs operational and administrative actions. |
| `Role` | A named grouping of access rights assigned to users. |
| `Permission` | An individual authorization capability that can be associated with roles. |
| `Role_Permission` | Association between a role and a permission; supports the many-to-many role/permission relationship. |

The diagram associates each user with one role. It does not show a direct user-to-permission relationship or multiple roles per user.

### Core Records

| Entity | Responsibility |
| --- | --- |
| `Customer` | A customer record associated with sales and customer payments. |
| `Item` | A product or service that can appear in sale and purchase line items. |
| `Category` | A grouping used to organize items. |
| `Supplier` | A supplier or vendor associated with purchase orders and supplier-side payments. |

### Sales

| Entity | Responsibility |
| --- | --- |
| `Sale_Order` | The sales transaction header, associated with the customer and user who processes it. |
| `Sale_Item` | A line in a sale order that references an item. |
| `Sale_Payment` | A payment record associated with a sale order, allowing an order to have multiple payment records. |

### Purchasing

| Entity | Responsibility |
| --- | --- |
| `Purchase_Order` | The purchase transaction header, associated with a supplier and user. |
| `Purchase_Item` | A line in a purchase order that references an item. |
| `Purchase_Payment` | A payment record associated with a purchase order; multiple records may be associated with one order. |

### Customer and Supplier Finance

| Entity | Responsibility |
| --- | --- |
| `Customer_Payment` | The customer-side payment entity linked to a customer. A second entity with this same name is drawn beside `Supplier` and linked to it; its intended name and purpose need confirmation. |

### Audit and History

| Entity | Responsibility |
| --- | --- |
| `Customer_Log` | History of changes or events concerning a customer, attributed to a user. |
| `Sale_Log` | History of changes or events concerning a sale order, attributed to a user. |
| `Item_Log` | History of changes or events concerning an item, attributed to a user. |
| `Category_Log` | History of changes or events concerning a category, attributed to a user. |
| `Purchase_Log` | History of changes or events concerning a purchase order, attributed to a user. |
| `Supplier_Log` | History of changes or events concerning a supplier, attributed to a user. |

The diagram does not specify the log payload, event types, or whether logs capture before-and-after values.

## Relationships and Cardinalities

The following cardinalities reflect the ERD's crow's-foot notation. “Zero or many” means the relationship permits no related rows or multiple related rows; transaction validation may impose stricter rules when an order is finalized.

### Access Control

| Relationship | Cardinality and meaning |
| --- | --- |
| `Role` to `User` | One role can be assigned to zero or many users. Each user is associated with exactly one role. |
| `Role` to `Role_Permission` | One role can have zero or many role-permission associations. Each association references exactly one role. |
| `Permission` to `Role_Permission` | One permission can have zero or many role-permission associations. Each association references exactly one permission. |

Together, `Role_Permission` makes the relationship between roles and permissions many-to-many.

### Sales

| Relationship | Cardinality and meaning |
| --- | --- |
| `Customer` to `Sale_Order` | One customer can have zero or many sale orders. Each sale order references exactly one customer. |
| `User` to `Sale_Order` | One user can process zero or many sale orders. Each sale order is associated with exactly one user. |
| `Sale_Order` to `Sale_Item` | One sale order can contain zero or many sale items. Each sale item belongs to exactly one sale order. |
| `Item` to `Sale_Item` | One item can appear in zero or many sale items. Each sale item references exactly one item. |
| `Sale_Order` to `Sale_Payment` | One sale order can have zero or many sale payments. Each sale payment belongs to exactly one sale order. |

### Purchasing

| Relationship | Cardinality and meaning |
| --- | --- |
| `Supplier` to `Purchase_Order` | One supplier can have zero or many purchase orders. Each purchase order references exactly one supplier. |
| `User` to `Purchase_Order` | One user can be associated with zero or many purchase orders. Each purchase order is associated with exactly one user. |
| `Purchase_Order` to `Purchase_Item` | One purchase order can contain zero or many purchase items. Each purchase item belongs to exactly one purchase order. |
| `Item` to `Purchase_Item` | One item can appear in zero or many purchase items. Each purchase item references exactly one item. |
| `Purchase_Order` to `Purchase_Payment` | One purchase order can have zero or many purchase payments. Each purchase payment belongs to exactly one purchase order. |

### Core Records and Finance

| Relationship | Cardinality and meaning |
| --- | --- |
| `Category` to `Item` | One category can contain zero or many items. Each item is associated with exactly one category. |
| `Customer` to customer-side `Customer_Payment` | One customer can have zero or many customer payment records. Each such payment references exactly one customer. |
| `Supplier` to supplier-side payment entity | One supplier can have zero or many payment records. Each such payment references exactly one supplier. The entity is labeled `Customer_Payment` in the ERD. |

### Audit and History

The ERD connects each log to its subject record and to a user:

| Log entity | Subject record | Cardinality and meaning |
| --- | --- | --- |
| `Customer_Log` | `Customer` | A customer can have zero or many log entries; each entry refers to one customer and one user. |
| `Sale_Log` | `Sale_Order` | A sale order can have zero or many log entries; each entry refers to one sale order and one user. |
| `Item_Log` | `Item` | An item can have zero or many log entries; each entry refers to one item and one user. |
| `Category_Log` | `Category` | A category can have zero or many log entries; each entry refers to one category and one user. |
| `Purchase_Log` | `Purchase_Order` | A purchase order can have zero or many log entries; each entry refers to one purchase order and one user. |
| `Supplier_Log` | `Supplier` | A supplier can have zero or many log entries; each entry refers to one supplier and one user. |

## Data Integrity and Transaction Rules

These rules follow from the relationships in the ERD or are validation considerations for implementing them:

- A sale order must reference one customer and one processing user; a purchase order must reference one supplier and one user.
- Every sale or purchase line belongs to one order and references one item. The line entity is the place to store order-specific item details once its attributes are designed.
- An item belongs to one category. If uncategorized items are required, the category relationship must be made optional or an explicit default category must be used.
- Each payment record belongs to one parent sale or purchase order, as applicable. Payment amount, method, date, and reference fields are not specified by the ERD.
- Although the diagram allows zero line items and zero payment rows at the relationship level, application rules should determine whether an order can be completed without at least one line item or payment.
- Role-permission associations should be unique per role and permission pair to avoid duplicate grants.
- Each audit log entry should retain its subject and acting user so that history remains attributable. Log retention and immutability requirements are not defined by the ERD.

## ERD Clarification

The diagram contains two blue entities both labeled `Customer_Payment`: one is connected to `Customer`, and the other to `Supplier`. The supplier-side entity likely represents supplier payments, but the ERD does not confirm its intended name. Before implementing the schema, confirm whether it should be renamed to `Supplier_Payment` or modeled differently.

The ERD also requires every sale order to reference a customer. If the POS must support walk-in sales without a known customer, decide whether to use a designated guest customer or make the customer relationship optional.

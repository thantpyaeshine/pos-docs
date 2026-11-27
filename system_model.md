# System Data & Entity Model

This section describes the system's entities, data structures, relationships, and business transactions.

## Main Entities

### User

- Represents a system user, including administrators, employees, moderators, etc. The only contributor of the system application.
- An administrator has the super user privileges. An admin defines the roles, permissions, and access levels for other users, including other admins.
- A user can perform various actions within the system. In fact, they are the primary contributors of the system.
- A user will have assigned role(s) that define their permissions and access levels within the system.
- Every major action performed by a user within the system is typically logged for auditing and tracking purposes.

### Customer

- A customer represents an individual or organization that interacts with the system, typically by purchasing products or services.
- A loyal customer can have an account balance or credit within the system, which may be used for future purchases or transactions.
- A customer can occur in the following contexts:
  - As a purchaser of products or services.
  - As an initiator of a payment transaction for credit re-payment within the system.

### Supplier

- Represents a supplier or vendor providing products or services to the system.
- Does not actively contribute to the system application.
- A supplier is the only entity responsible for providing products or services to the system.
- A purchase order is created every time the supplier provides products or services to the system.
- The store can proceed purchases with credits according to supplier.
- The store shall create purchase payments to settle the amounts owed to the supplier.

### Category

- A category represents a classification or grouping of items within the system.
- Each category can have multiple items associated with it.
- Changes to a category's attributes will be tracked and recorded within the system for auditing and reference purposes.

### Item

- Represents a product or service offered by the system.
- Each item belongs to a specific category within the system.
- An item's stock is reflected everytime a purchase or sale transaction involving the item occurs within the system.
- Changes to item's attributes will be tracked and recorded within the system for auditing and reference purposes.

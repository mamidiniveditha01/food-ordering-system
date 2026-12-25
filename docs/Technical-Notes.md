# Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    RESTAURANTS ||--o{ MENU_CATEGORIES : contains
    MENU_CATEGORIES ||--o{ MENU_ITEMS : contains
    RESTAURANTS ||--o{ ORDERS : receives
    ORDERS ||--|{ ORDER_ITEMS : includes
    MENU_ITEMS ||--o{ ORDER_ITEMS : references
    RESTAURANTS o|--o{ USERS : employs

    USERS {
        bigint id PK
        varchar name
        varchar email
        varchar role
        bigint restaurant_id FK
    }

    RESTAURANTS {
        bigint id PK
        varchar name
        text address
    }

    MENU_CATEGORIES {
        bigint id PK
        bigint restaurant_id FK
        varchar name
    }

    MENU_ITEMS {
        bigint id PK
        bigint category_id FK
        varchar name
        numeric price
        boolean is_available
    }

    ORDERS {
        bigint id PK
        bigint user_id FK
        bigint restaurant_id FK
        varchar status
        numeric total_amount
    }

    ORDER_ITEMS {
        bigint id PK
        bigint order_id FK
        bigint menu_item_id FK
        varchar item_name_snapshot
        integer quantity
        numeric price_snapshot
    }

### Step 8: Create Technical Notes

Run:

```powershell
@'
# Technical Notes

## Architecture
The project follows a client-server architecture.

- Frontend: React Native with Expo.
- Backend: Node.js and Express.js.
- Database: PostgreSQL hosted on Supabase.

## Authentication
- Passwords are stored as secure hashes using bcrypt.
- JWT is used for authentication.
- Protected APIs validate user identity and role.

## Order Processing
- Customers can place orders from restaurant menus.
- The backend calculates the order total using current database prices.
- The backend stores item name and price snapshots in order_items.
- Customers can view their order history.

## Order Status
The supported order statuses are:
- placed
- accepted
- rejected
- preparing
- ready
- completed

## Security
- Database credentials are stored in environment variables.
- The .env file is excluded from Git.
- Backend validation is required for order ownership and status updates.

## Current Development Status
The mobile application starter screen and PostgreSQL database schema have been created. Backend database connectivity and API implementation are still in progress.

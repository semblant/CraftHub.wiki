# ERD and Database Schema
This page details the database schema for the CraftHub App.

## Tables
### Users
- id (Primary Key) - user ID
- name - user name
- email - user email
- password - user hashed password
- phone - user phone number
- profile_pic_url - user profile pic
- created_at - user creation tracking
- is_admin (Boolean) - indicate admin

### Items
- id (Primary Key) - item ID
- user_id (Foreign Key) - Item with specific created user (user_id)
- category_id (Foreign Key) - category associated with item
- title - item title
- description - item description
- price - item price
- status (e.g., Available, Sold) - item status
- created_at - item creation tracking

### ItemImages
- id (Primary Key) - image url ID
- item_id (Foreign Key) - item ID associated with image
- image_url - image url associated with item image

### Categories
*Need to decide which categories, what the categories are. Ex., do we want to classify categories like scarf, knitwear, fiber arts, for one item*
- id (Primary key) - category ID
- category_name - name of category

### Favorites
*Ensure to use unique constraints on both FKs to prevent duplicates*
- id (Primary Key) - favourite ID
- user_id (Foreign Key) - favourite with specific user
- item_id (Foreign Key) - favourite with specific item

### Messages
- id (Primary Key) - message ID
- sender_id (Foreign Key) - message with specific sender
- receiver_id (Foreign Key) - message with specific receiver
- item_id (Foreign Key) - message about specific item
- content - message content
- timestamp - message creation tracking
- status - message state (read, unread, etc)
- type - message classification (negotiation, inquiry, etc)

### Relationships
- `Users.id` 1&rarr;M `Items.user_id`: A user can create multiple items.
- `Users.id` 1&rarr;M `Favourites.user_id`: A user can have multiple favourites.
- `Users.id` 1&rarr;M `Messages.sender_id`: A user can send multiple messages
- `Users.id 1&rarr;M `Messages.receiver_id`: A user can receive multiple messages
- `Items.id` 1&rarr;M `ItemImages.item_id`: An item can have multiple images.
- `Items.id` 1&rarr;M `Favourites.item_id`: An item can have multiple favourites.
- `Items.id` 1&rarr;M `Messages.item_id`: An items can be in multiple messages
- `Categories.id` 1&rarr;M `Items.category_id`: A category belongs to multiple items
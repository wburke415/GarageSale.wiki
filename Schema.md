Users:

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `firstname`      | string      |   not null, ,unique |
| `lastname`      | string      |   not null, ,unique |
| `username`      | string      |   not null, ,unique, indexed |
| `email` | string      |    not null, unique, indexed |
| `business` | boolean      |    not null, default false |
| `password_digest` | string      |    not null, unique |
| `session_token` | string      |    not null, unique, indexed |


Products:

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer| not null, primary key, indexed |
| `seller_id` | integer     |    not null, foreign key, indexed |
| `category_id` | integer     |    not null, foreign key, indexed |
| `payment_policy_id` | integer     |    not null, foreign key, indexed |
| `shipping_policy_id` | integer     |    not null, foreign key, indexed |
| `return_policy_id` | integer     |    not null, foreign key, indexed |
| `location_id` | integer     |    not null, foreign key, indexed |
| `title`      | string     |   not null |
| `subtitle` | string      |     |
| `sku` | string      |     |
| `upc` | string      |    not null |
| `condition` | integer      |    not null |
| `condition_description` | string      |     |
| `auction` | boolean      |    not null |
| `duration` | integer      |    not null |
| `starting_price` | float      |    not null |
| `bin price` | float      |     |
| `reserve_price` | float      |     |
| `quantity` | integer      |    not null, default 1 |
| `private` | boolean      |    not null, default false |


Images

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `product_id`      | integer      |   not null, foreign key, indexed |
| `image_url` | string      |    not null |


Messages

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `sender_id`      | integer      |   not null, foreign key, indexed |
| `receiver_id`      | integer      |   not null, foreign key, indexed |
| `title` | string      |    not null |
| `body` | text      |    not null |


Feedback

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `author_id`      | integer      |   not null, foreign key, indexed |
| `receiver_id`      | integer      |   not null, foreign key, indexed |
| `item_id`      | integer      |   not null, foreign key, indexed |
| `buyer` | boolean      |    not null |
| `rating` | integer      |    not null |
| `comment` | string      |    not null |

Completed Sales

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `item_id`      | integer      |   not null, foreign key, indexed |
| `buyer_id` | integer      |    not null, foreign key, indexed |


Watched Items

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `item_id`      | integer      |   not null, foreign key, indexed |
| `watcher_id` | integer      |    not null, foreign key, indexed |

Categories

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `category_id`      | integer      |   not null, foreign key, indexed |
| `parent_category_id` | integer      |    foreign key, indexed |

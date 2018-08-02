Users:

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `username`      | integer      |   not null, ,unique, indexed |
| `email` | string      |    not null, unique, indexed |
| `business` | boolean      |    not null, default false |
| `password_digest` | string      |    not null, unique |
| `session_token` | string      |    not null, unique, indexed |


Products:

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| `id`      | integer| not null, primary key, indexed |
| `seller_id` | integer     |    not null, foreign key, indexed |
| `title`      | string     |   not null |
| `subtitle` | string      |     |
| `sku` | string      |    not null |
| `condition` | string      |    not null |
| `condition_description` | string      |     |
| `auction` | boolean      |    not null |
| `duration` | string      |    not null |
| `starting_price` | float      |    not null |
| `bin price` | float      |     |
| `reserve_price` | float      |     |
| `taxes` | decimal      |    not null, default 0 |
| `quantity` | integer      |    not null, default 1 |
| `private` | boolean      |    not null, default false |
| `category_id` | integer      |    not null |


Payment & Shipping Policies

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `item_id`      | integer      |   not null, foreign key, indexed |
| `payment_policy` | string      |    not null |
| `shipping_policy` | string      |    not null |
| `item_location` | string      |    not null |
| `allow_returns` | boolean      |    not null, default true |
| `days_to_return` | integer      |    not null, default 14 |


Images

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `item_id`      | integer      |   not null, foreign key, indexed |
| `image_url` | string      |    not null |


Messages

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `sender_id`      | integer      |   not null, foreign key, indexed |
| `receiver_id`      | integer      |   not null, foreign key, indexed |
| `title` | string      |    not null |
| `body` | text      |    not null |


Feedback

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `user_id`      | integer      |   not null, foreign key, indexed |
| `item_id`      | integer      |   not null, foreign key, indexed |
| `buyer` | boolean      |    not null |
| `rating` | integer      |    not null |
| `comment` | string      |     | |

Completed Sales

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `item_id`      | integer      |   not null, foreign key, indexed |
| `buyer_id` | integer      |    not null, foreign key, indexed |
| `seller_id` | integer      |    not null, foreign key, indexed |


Watched Items

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `item_id`      | integer      |   not null, foreign key, indexed |
| `watcher_id` | integer      |    not null, foreign key, indexed |

Categories

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key, indexed |
| `category_id`      | integer      |   not null, foreign key, indexed |
| `parent_category_id` | integer      |    foreign key, indexed |

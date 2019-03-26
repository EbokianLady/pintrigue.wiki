## users
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`email`|string|not null, indexed, unique|
|`session_token`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`username`|string|not null, unique|
|`first_name`|string||
|`last_name`|string||
|`description`|string||
|`location`|string||
|`photo_url`|string||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `email, unique: true`
* index on `session_token, unique: true`

## boards
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`creator_id`|integer|not null, indexed, foreign_key|
|`name`|string|not null|
|`description`|text||
|`is_public`|boolean|default true|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `creator_id` references `users`
* index on `creator_id`

## pins
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`link_url`|string|null|
|`image_url`|string|null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## pin_joins
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`pin_id`|integer|not null, indexed, foreign_key|
|`board_id`|integer|not null, indexed, foreign_key|
|`description`|text||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `pin_id` references `pins`
* `board_id` references `boards`
* index on `board_id`
* index on `pin_id`

## follows
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`follower_id`|integer|not null, indexed, foreign key|
|`followed_type`|string|not null, indexed|
|`followed_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `follower_id` references `users`
* `followed_type` references `users` or `boards`
* `followed_id` references the `primary_id` on the type's table
* index on `[:followed_type, :followed_id], unique: true`
* index on `follower_id`

## likes
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`pin_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references `users`
* `pin_id` references `pins`
* index on `[:user_id, :pin_id], unique: true`
* index on `user_id`

## users
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`email`|string|not null, indexed, unique|
|`session_token`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`username`|string|not null, unique|
|`age`|integer|not null|
|`first_name`|string||
|`last_name`|string||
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
|`category`|string|not null|
|`is_public`|boolean|default true|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `creator_id` references `users`
* index on `creator_id`

## pins
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`board_id`|integer|not null, indexed, foreign_key|
|`title`|string|not null|
|`description`|text||
|`link_url`|string|null|
|`image_url`|string|null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `board_id` references `boards`
* index on `board_id`

## user_follows
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`follower_id`|integer|not null, indexed, foreign key|
|`followee_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `follower_id` references `users`
* `followee_id` references `users`
* index on `[:follower_id, :followee_id], unique: true`
* index on `follower_id`

## board_follows
| column name | data type | details |
|:-|:-:|:-|
|`id`|integer|not null, primary key|
|`follower_id`|integer|not null, indexed, foreign key|
|`board_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `follower_id` references `users`
* `board_id` references `boards`
* index on `[:follower_id, :board_id], unique: true`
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

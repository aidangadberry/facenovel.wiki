## `users`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `email`       | string        | not null, unique, indexed
| `fname`       | string        | not null
| `lname`       | string        | not null
| `user_url`    | string        | not null, unique, indexed
| `birthday`    | date          | not null
| `sex`         | string        | not null
| `password_digest` | string    | not null
| `session_token` | string      | not null, unique
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

<!-- Maybe split into users / user_data -->

## `friends`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `requesting_id`     | integer       | not null, foreign key, indexed
| `receiving_id` | integer    | not null, foreign key, indexed
| `accepted`    | boolean      | not null, default: false
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

## `posts`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `author_id`   | integer       | not null, foreign key, indexed
| `body`        | text          | not null
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

## `likes`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `user_id`     | integer       | not null, foreign key, indexed
| `post_id`     | integer       | not null, foreign key, indexed
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

## `photos`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `image_url`   |
| `author_id`   | integer       | not null, foreign key, indexed
| `caption`     | text          | optional
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

## `comments`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `author_id`   | integer       | not null, foreign key, indexed
| `post_id`     | integer       | not null, foreign key, indexed
| `body`        | text          | not null
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

## `users`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `email`       | string        | not null, unique, indexed
| `fname`       | string        | optional
| `lname`       | string        | optional
| `user_url`    | string        | not null, unique, indexed
| `birthday`    | date          | optional
| `sex`         | string        | optional
| `password_digest` | string    | not null
| `session_token` | string      | not null, unique, indexed
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

> Note: For testing purposes, only email and password are <br/> required for user creation. If the name inputs are not filled <br/> in, Faker will generate a random name for the user

## `friends`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `requesting_id`     | integer       | not null, foreign key, indexed
| `requested_id` | integer    | not null, foreign key, indexed
| `accepted`    | boolean      | not null, default: false
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

## `posts`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `author_id`   | integer       | not null, foreign key, indexed
| `recipient_id`| integer       | not null, foreign key, indexed
| `body`        | text          | not null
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
| `author_id`   | integer       | not null, foreign key, indexed
| `image_url`   | string        | not null
| `caption`     | text          | optional
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

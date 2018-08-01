## `users`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `user_url`    | string        | not null, unique, indexed
| `email`       | string        | not null, unique, indexed
| `password_digest` | string    | not null
| `session_token` | string      | not null, unique
| `fname`       | string        | not null
| `lname`       | string        | not null
| `birthday`    | date          | not null
| `sex`         | string        | not null
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

<!-- Maybe split into users / user_data -->

## `friends`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `user_id`     | integer       | not null, foreign key, indexed
| `friend_user_id` | integer    | not null, foreign key, indexed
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

## `photos`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `author_id`   | integer       | not null, foreign key, indexed
| `post_id`     | integer       | not null, foreign key, indexed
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

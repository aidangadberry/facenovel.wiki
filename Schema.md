# Schema #

## `users`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `fname`       | string        | not null
| `lname`       | string        | not null
| `email`       | string        | not null
| `password`    | string        | not null
| `birthday`    | date          | not null
| `sex`         | string        | not null

## `posts`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `author_id`   | integer       | not null, foreign key
| `body`        | text          | not null

## `comments`

| column name   | datatype      | details
| ------------- |---------------| ------
| `id`          | integer       | not null, primary key
| `author_id`   | integer       | not null, foreign key
| `post_id`     | integer       | not null, foreign key
| `body`        | text          | not null
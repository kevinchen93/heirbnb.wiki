## `users`
| column name          | data type             | details                    |
| -------------------- |:---------------------:| --------------------------:|
| `id`                 | integer               | not null, primary key      |
| `first_name`         | string                | not null, indexed          |
| `last_name`          | string                | not null, indexed          |
| `email`              | string                | not null, indexed, unique  |
| `img_url`	       | string	               |                            |
| `password_digest`    | string	               | not null                   |
| `session_token`      | string	               | not null, indexed, unique  |
| `created_at`	       | datetime              | not null                   |
| `updated_at`	       | datetime              | not null                   | 

- index on `first_name`
- index on `last_name`
- index on `session_token, unique: true`

## `listings`
| column name        | data type           | details                           |
| ------------------ |:-------------------:| ---------------------------------:|
| `id`               | integer             | not null, primary key             |
| `title`            | string              | not null                          |
| `lat`              | string              | not null                          |
| `lng`              | string              | not null                          |
| `description`      | text                | not null                          |
| `host_id`          | integer             | not null, indexed, foreign key    |
| `created_at`	     | datetime            | not null                          |
| `updated_at`	     | datetime            | not null                          | 

- `host_id` references `users`
- index on `host_id`

## `bookings`
| column name          | data type           | details                        |
| -------------------- |:-------------------:| ------------------------------:|
| `id`                 | integer             | not null, primary key          |
| `guest_id`           | integer             | not null, indexed, foreign key |
| `listing_id`         | integer             | not null, indexed, foreign key |
| `start_date`	       | date                | not null                       |
| `end_date`	       | date                | not null                       |
| `created_at`	       | datetime            | not null                       |
| `updated_at`	       | datetime            | not null                       | 
  
- `guest_id` references `users`
- `listing_id` references `listings`
- index on `guest_id` and `listing_id`

## `reviews`
| column name          | data type           | details                        |
| -------------------- |:-------------------:| ------------------------------:|
| `id`                 | integer             | not null, primary key          |
| `body`               | text                | not null                       |
| `rating`             | integer             | not null                       |
| `booking_id`         | integer             | not null, indexed, foreign key |
| `reviewer_id`        | integer             | not null, indexed, foreign key |
| `created_at`	       | datetime            | not null                       |
| `updated_at`	       | datetime            | not null                       | 

- `booking_id` references `bookings`
- `reviewer_id` references `users`
- index on `reviewer_id` and `booking_id`, `unique: true`

## `photos`   
| column name          | data type           | details                        |
| -------------------- |:-------------------:| ------------------------------:|
| `id`                 | integer             | not null, primary key          |
| `img_url`            | string              | not null                       |
| `poster_id`          | integer             | not null, indexed, foreign key |
| `listing_id`         | integer             | not null, indexed, foreign key |
| `created_at`	       | datetime            | not null                       |
| `updated_at`	       | datetime            | not null                       | 

- `poster_id` references `users`
- `listing_id` references `listings`
- index on `listing_id` and `poster_id`

## `messages`
| column name          | data type           | details                        |
| -------------------- |:-------------------:| ------------------------------:|
| `id`                 | integer             | not null, primary key          |
| `body`               | text                | not null                       |
| `sender_id`          | integer             | not null, indexed, foreign key |
| `receiver_id`        | integer             | not null, indexed, foreign key |
| `created_at`	       | datetime            | not null                       |
| `updated_at`	       | datetime            | not null                       | 
  
- `sender_id` references `users`
- `receiver_id` references `users`
- index on `user_id` and `receiver_id`
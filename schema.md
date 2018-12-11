## `users`

column name     | data type | details
----------------|-----------|----------
id              | integer   | not null
email           | string    | not null, unique
f_name          | string    | not null
l_name          | string    | not null
session_token   | string    | not null, index
password_digest | string    | not null, index

+ Index on `:username, unique: true`
+ Index on `:session_token, unique: true`

## `buisnesses`

column name     | data type | details
----------------|-----------|----------
id              | integer   | not null
name            | string    | not null
longitude       | float     | not null
latitude        | float     | not null
address         | string    | not null
city            | string    | not null
state           | string    | not null
zip_code        | string    | not null
owner_id        | integer   |
price           | string    | not null
phone_number    | string    |
hours           | string    |

+ `owner_id` is a reference to `users`
+ index on `:name, unique: ture`
+ `:price, inclusion: {in: ['$', '$$', '$$$', '$$$$', '$$$$$']}`

## `reviews`

column name     | data type | details
----------------|-----------|----------
id              | integer   | not null
user_id         | integer   | not null
buisness_id     | integer   | not null
rating          | integer   | not null
body            | text      |

+ `user_id` is a reference to `users`
+ `buisness_id` is a reference to `buisnesses`
+ index `[:user_id, :buisness_id], unique: true`
+ able to leave a rating with out writing a review
+ `:rating, inclusion: {in: [1,2,3,4,5]}`

## `tags`

column name     | data type | details
----------------|-----------|----------
id              | integer   | not null
name            | string    | not null

+ tags are different categories that you can search by

## `taggings`

column name     | data type | details
----------------|-----------|----------
id              | integer   | not null
tag_id          | integer   | not null
buisness_id     | integer   | not null

+ index `[:tag_id, :buisness_id], unique: true`
+ `tag_id` is a reference to `tags`
+ `buisness_id` is a reference to `buisnesses`


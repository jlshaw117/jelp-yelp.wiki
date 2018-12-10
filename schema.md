## Users

column name     | data type | details
----------------|-----------|----------
id              | integer   | not null
email           | string    | not null, unique
f_name          | string    | not null
l_name          | string    | not null
session_token   | string    | not null, index
password_digest | string    | not null, index

## Buisness

column name     | data type | details
----------------|-----------|----------
id              | integer   |not null indexed
name            | string    |not null unique index
category        | string    |not null
address         | string    |not null
city            | string    |not null
state           | string    |not null
owner_id        | integer   |
price           | string    |not null
phone_number    | string    |
hours           | string    |

## Reviews

column name     | data type | details
----------------|-----------|----------
user_id         | integer   | not null, indexed
buisness_id     | integer   | not null, indexed
raiting         | integer   | not null
body            | text      |

## Tags

column name     | data type | details
----------------|-----------|----------
name            | string    |not null

## Taggings

column name     | data type | details
----------------|-----------|----------
tag_id          | integer   | not null, indexed
buisness_id     | integer   | not null, indexed

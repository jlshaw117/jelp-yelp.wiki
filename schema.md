##Users

column name     | data type | details
----------------|-----------|----------
id              | integer   | not null
email           | string    | not null, unique
session_token   | string    | not null, index
password_digest | string    | not null, index

##Buisness

column name     | data type | details
----------------|-----------|----------
id              | integer   |not null
name            | string    |not null unique index
address         | string    |not null
city            | string    |not null
state           | string    |not null
owner_id        | integer   |
price           | string    |not null
phone_number    | string    |
hours           | string    |

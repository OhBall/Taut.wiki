# Users
Column Name | Data Type | Details
------------|-----------|---------
id          | integer | not null, primary key
email       | string    | not null, unique, indexed
username | string |
img_url | string | not_null (w/ default)
password_digest | string | not_null
session_token | string | not null, unique, indexed
created_at | datetime | not null
updated_at | datetime | not null
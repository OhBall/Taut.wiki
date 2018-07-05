# Database Schema

## universal to all tables
Column Name | Data Type | Details
------------|-----------|---------
created_at  | datetime  | not null
updated_at  | datetime  | not null


## users
Column Name     | Data Type | Details
----------------|-----------|---------
id              | integer   | not null, primary key
email           | string    | not null, unique, indexed
username        | string    | not null, default to email
img_url         | string    | not_null (w/ default)
password_digest | string | not_null
session_token   | string  | not null, unique, indexed

- has_many :messages
- has_many :permissions
- has_many :permitted_channels, through :permissions
- has_many :subscriptions
- has_many :subscribed_conversations, through :subscriptions


## messages
Column Name       | Data Type | Details
------------------|-----------|---------
id                | integer   | not null, primary key
body              | string    | not null
user_id           | integer   | not null, indexed
conversation_id   | integer   | not null, polymorphic association, indexed
conversation_type | string    | not null, polymorphic association

- belongs_to :user
- belongs_to :conversation, polymorphic: true


## subscriptions (joins table)
Column Name       | Data Type | Details
------------------|-----------|---------
id                | integer   | not null, primary key
user_id           | integer   | not null
conversation_id   | integer   | not null, polymorphic association, indexed
conversation_type | string    | not null, polymorphic association

- belongs_to :user 
- belongs_to :conversation, polymorphic: true


## channels
Column Name | Data Type | Details
------------|-----------|---------
id          | integer   | not null, primary key
name        | string    | not null
private?    | boolean   | not null

- has_many :messages, as :conversation
- has_many :permissions
- has_many :permitted_users, through :permissions
- has_many :subscriptions, as :conversation
- has_many :subscribed_users, through :subscriptions


## permissions (joins table)
Column Name | Data Type | Details
------------|-----------|---------
id          | integer   | not null, primary key
channel_id  | integer   | not null, indexed
user_id     | integer   | not null, indexed

- belongs_to :user 
- belongs_to :channel


## dm_conversations
Column Name | Data Type | Details
------------|-----------|---------
id          | integer   | not null, primary key

- has_many :messages, as :conversation
- has_many :subscriptions, as :conversation
- has_many :subscribed_users, through :subscriptions
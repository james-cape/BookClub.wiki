https://app.quickdatabasediagrams.com/#/

# Modify this code to update the DB schema diagram.
# To reset the sample schema, replace everything with
# two dots ('..' - without quotes).

books
---------
id PK int IDENTITY
title string
pages int
year int
cover_url string
created_at dateTime
updated_at dateTime

authors
--------
id PK int IDENTITY
name string
created_at dateTime
updated_at dateTime

users
--------
id PK int IDENTITY
username string
created_at dateTime
updated_at dateTime

reviews
-------
id PK int IDENTITY
headline string
body text
rating integer
created_at dateTime
updated_at dateTime
user_id bigint FK >- users.id
book_id bigint FK >- books.id

author_books
---------------
id PK int IDENTITY
book_id bigint FK >-< books.id
author_id bigint FK >-< authors.id

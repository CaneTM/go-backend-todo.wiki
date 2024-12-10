**All endpoints start with ```/api```**

## `GET /users`

Retrieves all users from the database

## `POST /users`

Creates a user and stores it in the database

Body:

```json
{
    "username": "string"
    "hash": "string"
}
```

- username: the user's username
- hash: the *plaintext* password that will be hashed
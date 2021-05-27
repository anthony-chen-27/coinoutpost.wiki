# HTML
* GET / StaticPagesController#root

# API

## `users`
* `GET /api/user/:id` - returns user information and all info associated with the user, holdings, transactions, etc only when logged in user_id is same as :id
* `POST /api/users` - signs up user

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `transactions`
* `POST /api/transactions/` - posts a transaction to transactions database, controller will also handle updating of holdings table

## `holdings`
* No API endpoints on holdings, updates to holdings table will be handled by controllers in transactions

## `coins`
* `GET /api/coins` - return all coin information
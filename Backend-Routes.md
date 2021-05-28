# HTML
* `GET /` `StaticPagesController#root`

# API

## `users`
* `GET /api/user/:id` - returns user information and all info associated with the user, holdings, transactions, etc of currently logged in user.
* `POST /api/users` - signs up user

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `transactions`
* `POST /api/transactions/` - posts a transaction to transactions database, controller will also handle updating of holdings table. Accepts params of [sender_id, receiver_id, coin_id, amount], sender_id or receiver_id can be null but not both, see transactions table in schema for more details.

## `holdings`
* No API endpoints on holdings, updates to holdings table will be handled by controllers in transactions

## `coins`
* `GET /api/coins` - return all coin information
A To-do List for our project (just to keep track of what functionality is not implemented yet) -

* User
  - [x] ~~User model and database connection~~
  - [x] ~~Authentication and session management, middleware, utils~~
  - [x] ~~Login, register forms, components~~
  - [ ] Logout redirect - After clicking logout button, redirect to landingPage, instead stays on same page
* Lists
  - [x] ~~List model and database connection~~
  - [x] ~~Server routes (add, edit, delete)~~
  - [ ] Client routes (edit, delete), ~~pages~~, components (add new list rem.), ~~populated with DB~~
* Products
  - [x] ~~Product model and database connection~~
  - [x] ~~Server routes (add, delete)~~
  - [x] ~~Private route redirect and global context state~~
  - [ ] Client routes (~~add~~, delete), ~~pages~~, components (add new product drop-down rem.), populated with DB
* Price Watcher (Cron job)
  - [x] ~~Get array of product urls from DB~~
  - [x] ~~Async scraper problem, replace log with DB price update~~
* Friends
  - [ ] Search friends
  - [ ] Add friends
  - [ ] Remove friends
* Notifications
  - [ ] Send notification of price change
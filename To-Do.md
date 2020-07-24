A To-do List for our project (just to keep track of what functionality is not implemented yet) -

* User
  - [x] ~~User model and database connection~~
  - [x] ~~Authentication and session management, middleware, utils~~
  - [x] ~~Login, register forms, components~~
  - [x] ~~Logout redirect - After clicking logout button, redirect to landingPage, instead stays on same page~~
  - [x] ~~User profile image - update schema, setup Amazon S3, multer for image upload~~
  - [x] ~~Profile Page - Edit username and password page~~
* Lists
  - [x] ~~List model and database connection~~
  - [x] ~~Server routes (add, edit, delete)~~
  - [x] ~~Client routes (edit, delete), pages, components (add new list rem.), populated with DB~~
  - [x] ~~List cover image - update schema, setup Amazon S3, multer for image upload~~
  - [ ] Display info or warning after actions, such as snackbar(toast)
  - [ ] spinners, loading indicators
  - [x] ~~Public lists view~~
* Products
  - [x] ~~Product model and database connection~~
  - [x] ~~Server routes (add, delete)~~
  - [x] ~~Private route redirect and global context state~~
  - [x] ~~Client routes (add, delete), pages, components (add new product drop-down rem.), populated with DB~~
  - [x] ~~Product image - update schema, store scraped image url in DB~~
  - [ ] Display info or warning after actions, such as snackbar(toast)
  - [ ] spinners, loading indicators
  - [x] ~~Public products view~~
* Price Watcher (Cron job)
  - [x] ~~Get array of product urls from DB~~
  - [x] ~~Async scraper problem, replace log with DB price update~~
  - [x] ~~Make cron job more dynamic calculate time acc. to number of products~~
* Friends
  - [x] ~~Follow friends~~
  - [x] ~~Unfollow friends~~
* Notifications
  - [x] ~~Send notification of price change with separate page~~
  - [x] ~~Send notification of friends following~~
  - [ ] Send notification if friend adds a new product
* Scaling Features
  - [ ] Fetch users in search bar async BE as user types
  - [ ] FE lists and products pagination (infinite scroll)
  - [x] ~~Notifications page infinite scroll~~
  - [ ] Smarter friends suggestions
* Future
  - [ ] Private lists which won't be displayed in public user urls
  - [ ] Friends messaging functionality
  - [ ] Socketio for scraping active users' products first
  - [ ] Sendgrid for notification emails
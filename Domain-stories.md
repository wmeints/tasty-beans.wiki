# Domain stories

On this page you can review the domain stories that we based the sample application on. These domain stories are
described here using the [domain storytelling technique](https://www.bol.com/nl/nl/p/domain-storytelling/9300000042916584/?bltgh=j-cCZyg9GROoe5NJioBFAw.2_9.10.ProductTitle).

## User

The user of recommend-coffee is a coffee enthausiast who wants to discover new coffees that they might like. For this
purpose they can check-in with the coffee they bought so they get recommendations for other coffees they might like.

### Register account

![Register account domain story](images/register-account.jpg)

#### Assumptions

* The user has access to their e-mail account.

#### Comments

Users don't have to setup a password, we use temporary tokens to log the user in on the website. Because we use one-time
passwords on the website, the user has to verify their account before the profile becomes active.

### Login on the website

![Login on the website domain story](images/login.jpg)

#### Assumptions

* The coffee enthousiast has registered on the website.
* The user profile for the user is activated.
* The user has access to their e-mail address.

#### Comments

(None)

### Check-in

![Check in domain story](images/check-in.jpg)

#### Assumptions

* The user has an account and is logged in on the website
* The coffee has been registered before and can be found in the system
* The store has been registered before and can be found in the system

#### Comments

(None)

### Review recommended coffee

## Store owner

Store owners are regular uses, except that they have claimed one or more stores in the system. The reasoning here is
that a store owner may some day buy coffee at home and check-in on the website to review that coffee.

The primary goal for the store owner, however, is to use the system to determine which coffees are the most popular at
their store so they can target their marketing and sales efforts in the right spots.

### Claim store

### Review popularity of coffee

![Review popularity of coffee domain story](images/review-coffee-popularity.jpg)

#### Assumptions

* The store owner has claimed the store where the coffee is sold.

#### Comments

The ratings are expressed as a number of beans (1-5) and displayed as a histogram where we show the number of reviews
per bean rating.

Popularity score is calculated as follows:

```math
P = W * R + (1 - W) * R0
```

* P: Popularity of the item
* W: Weight of the item expressed as `max(n /  N, 1)` where `n` is the number of ratings for the item, and `N` is the
  total number of ratings in the system.
* R: the average rating for the item
* R0: The average rating of all items in the system.

### Review popularity of a store

![Review popularity of a store domain story](images/review-store-popularity.jpg)

#### Assumptions

* The store owner has claimed the store

#### Comments

The ratings for the store are based on the average rating for the coffee sold at the store. The popularity is therefore
derived from the popularity of the coffees.

Popularity score is calculated as follows:

```math
P = W * R + (1 - W) * R0
```

* P: Popularity of the store
* W: Weight of the item expressed as `max(n /  N, 1)` where `n` is the number of ratings for the coffees sold at the
  store, and `N` is the total number of ratings in the system.
* R: the average rating for the coffees sold at the store.
* R0: The average rating of all coffees in the system.

# Domain stories

## Coffee enthausiast

### Register account

### Login on the website

### Check-in

### Review recommended coffee

## Store owner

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

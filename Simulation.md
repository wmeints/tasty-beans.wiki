The tasty beans solution contains a simulation service that you can use to simulate customer behavior. This section of the wiki describes how to use the simulation service and covers the following topics:

- Configuring the simulation
- Simulation internals

## Configuring the simulation

You can configure the simulation by sending a request to `https://recommend.coffee/simulation/start` with the following payload:

```json
{
  "customerCount": 1,
  "profiles": [
    {
      "weight": 1.0,
      "profile": {
        "loyality": 0.99,
        "loyalityDecay": 0.05,
        "deliveryQualityLevel": 0.5,
        "deliveryQualityGrowth": 0.01,
        "productQuality": 0.5
      }
    }
  ]
}
```

In the request you can set `customerCount` to the number of customers you want in the population. Next, you can specify a number of customer profiles in the `profiles` property. Each profile has a weight set to it. Customer profiles with a higher weight are chosen more often. In each profile, you can specify a number of properties that we've described in the following table:

| Property              | Description                                                                                                                                                                     | Min Value | Max Value |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | --------- |
| loyalty               | Specifies how loyal a customer is. The higher this number, the less likely the customer is to cancel a subscription                                                             | 0         | 1         |
| loyalityDecay         | Specifies how fast the loyality should decay. A higher number means a faster decay                                                                                              | 0         | 1         |
| deliveryQualityLevel  | Specifies the minimum quality for delivery in a percentage of succesful deliveries. Failure to deliver will eventually trigger a cancellation check in the customer simulation. | 0         | 1         |
| deliveryQualityGrowth | Specifies how fast the `deliveryQualityLevel` should increase making it more likely that the customer cancels because of bad delivery quality                                   | 0         | 1         |
| productQuality        | Specifies how much the customer values good quality products. A higher value makes it harder to satisfy the customer.                                                           | 0         | 1         |

We recommend that you don't make too many customers as it may cause system performance problems. It doesn't necessarily crash the services but it will make simulation a lot slower.

Now that you have an understanding of setting up the simulation, let's explain how the simulation works internally.

## Simulation internals

The simulation is made out of two parts:

- The [Simulator][SIMULATOR_CODE] that controls the population of customers and routes traffic between the simulation and other services.
- The [Customer][CUSTOMER_CODE] that controls the behavior of a customer based on a [CustomerProfile][CUSTOMER_PROFILE_CODE]

We're using Actors to implement the simulation based on [Akka.NET][AKKA_NET]

### The customer actor

The customer actor simulates behavior of a single customer. It's controlled by a [CustomerProfile]. 
Every time a package is delivered, we evaluate the following:

- First, we rate the received product using a random rating.
- Next, we perform a loyality check based on the ratings of the products in the last three deliveries we received.
- We perform a general loyality check to determine whether the customer still feels like subscribing.
- We lower the loyality rating using the `loyalityDecay` in the customer profile.

Every time a package is lost we follow a slightly different flow:

- We increase the failed delivery counter.
- We perform a loyality check based on the precision of the deliveries.
- We increase the delivery precision expectation.

A loyalty check is done by rolling a dice and then measuring if the dice rolled higher than the loyality level.
If the dice rolls higher than the loyality level, the customer will still subscribe. Otherwise, the customer cancels
their subscription.

We're using a random rating as we don't have data to simulate customer ratings. We'll add this in a future release of
the demo.

### The simulator actor

The simulator actor controls the whole population. Whenever you start a simulation we'll perform the following operations:

- First, we'll register `n` customers in the application.
- When a `customermanagement.customer.registered.v1` event is received, we attach a customer actor to the registered customer.

After these steps, the simulation is running. Any events related to customers, shipments, and shipping orders are forwarded to the customer
for further simulation. 

The speed of the simulation is controlled by the `timer` micro-service. If you want to change the simulation speed you'll have to update the configuration of the `timer` service.

[SIMULATOR_CODE]: https://github.com/wmeints/tasty-beans/blob/main/services/simulation/src/application/Services/Simulation/Simulator.cs
[CUSTOMER_CODE]: https://github.com/wmeints/tasty-beans/blob/main/services/simulation/src/domain/Aggregates/CustomerAggregate/Customer.cs
[CUSTOMER_PROFILE_CODE]: https://github.com/wmeints/tasty-beans/blob/main/services/simulation/src/domain/Aggregates/CustomerAggregate/CustomerProfile.cs
[AKKA_NET]: https://getakka.net/index.html
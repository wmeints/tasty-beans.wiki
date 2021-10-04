This page describes the architecture of the application. We've used [Arc42](https://docs.arc42.org) as a template for this with some modifications.

## Goals and requirements

### Requirements overview

* Provide customers with recommendations on which coffee to buy
* Provide stores owners with information about which coffee is popular right now

### Quality goals

* Availability - The system is highly available, it doesn't fail when one of the parts fails.
* Performance - The system remains responsive when we're training the recommendations model.
* Maintainability - The system is easy to maintain, we don't have to release everything at once.

## Scope and context

### Buiness context

Recommend coffee is in the business of helping customers to find the finest coffee. We provide recommendations to people as to what coffee to buy from which stores. For store owners, we want to provide a good source of information on what is popular right now so they can provide customers with the right coffee brands.

//TODO: Provide a context diagram that shows the relation between the store owners, the customers, and the system.

### Technical context

From a technical standpoint, we have a solution that's a mix of search, recommendations, and a regular set of microservices.
The focus point of the solution is around the search and recommendation services.

//TODO: Provide the technical overview of the solution.

## Solution strategy

### Technology decisions

#### Use .NET 6 for the microservices

The business logic for the solution will be built using .NET 6 and C# 10. We want to use this framework as it demonstrates a modern way of building microservices that is easy to understand for most Microsoft developers.

#### Use Python 3.9 and scikit-learn for the recommendation engine

The recommendations will be generated from Python as this is a language that's widely used by data scientists and ML engineers.
We'll use scikit-learn to implement the recommendation engine as this framework is the most popular. Also, Scikit-learn models are 
the easiest to interpret using Explainable AI tools.

#### Use Azure Cognitive Search to implement the search capabilities

We'll be using Azure Cognitive Search to implement the search options in the application.
This search engine is easy to maintain for us and offers a wide set of options for us to implement more complex search operations.

## Design decisions

### Apply microservice architecture for the services

While you could argue that this application is not large enough for microservices, we're still going with this design pattern because it's what most companies are doing these days. We want to demonstrate with this sample solution how to connect analytics and ML workloads to microservices.

### Use a data lake for centralized analytics

We'll be using a central data lake for storing data that is indexed in the search engine and used in the MLOps processes.
We do this because that seems to be the favorite way of storing analytics data these days and we want to demonstrate how to integrate a data lake
into existing microservice architectures.

## Building blocks

### Overview

//TODO: Provide diagram

### Search

//TODO: Provide diagram

### Recommendations

//TODO: Provide diagram

### Catalog

//TODO: Provide diagram

### Checkin

//TODO: Provide diagram

### Ratings

//TODO: Provide diagram

### Profile

//TODO: Provide diagram

### Authentication

//TODO: Provide diagram

## Runtime scenarios

## Deployment

## Crosscutting concepts

## Quality

## Risks and technical debt
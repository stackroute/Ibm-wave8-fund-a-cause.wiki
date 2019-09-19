# INTRODUCTION TO MIRCROSERVICES:

A microservice is a small, loosely coupled distributed service. Microservice Architectures evolved as a solution to the scalability and innovation challenges with Monolith architectures (Monolith applications are typically huge – more 100, 000 line of code). It allows you to take a large application and decompose or break into easily manageable small components with narrowly defined responsibilities

# Monolithic Vs Microservice Architecture:
The business benefits of a microservices vs a monolithic architecture are significant. When deployed properly, a microservices based architecture can bring significant value to the business. That value can be expressed in both technical debt being avoided and a substantial increase in efficiency.
For example, technical debt from a monolithic code base is a measurable reality in traditional DevOps. With monolithic code, even segregated components share the same memory, as well as sharing access to the program itself. While that may make it a little easier to code interfaces and implement applications, it ultimately takes away the flexibility that should be a part the agile development process.
What’s more, a monolithic code base introduces an exponential level of inefficiency that increases technical debt. For example, chores such as bug resolution, interface modifications, adding capabilities, and other changes to applications, impacts the application as a whole, introducing downtime, as well as creating an environment where inefficiencies can unintentionally be introduced. Simply put, monolithic code bases are more time consuming to work with, are less adaptable and ultimately, more expensive to maintain, which in turn increase technical debt.
A microservices-based architecture eschews many of monolithic architecture’s problems that can create technical debt, and in turn, brings measurable cost savings in both time and speed to market.
Reducing technical debt is an important benefit offered by microservices; however, measurable savings do not end with just technical debt. Microservices offers other benefits to the business which can reduce costs and impact the bottom line. Those benefits include:
### Agility: 
By breaking down functionality to the most basic level and then abstracting the related services, DevOps can focus on only updating the relevant pieces of an application. This removes the painful process of integration normally associated with monolithic applications. Microservices speed development, turning it into a process that can be accomplished in weeks and not months.
### Efficiency:
Leveraging a microservices based architecture can result in a far more efficient use of code and underlying infrastructure. It is not uncommon to experience significant cost savings by as much as 50% by reducing the amount of infrastructure required to run a given application.
### Resiliency: 
By dispersing functionality across multiple services eliminates an applications susceptibility to a single point of failure. Resulting in applications which can perform better, experience less downtime and can scale on demand.
### Revenue: 
Faster iterations and decreased downtime can increase revenue (either using efficiencies created via a chargeback ideology or by improving user engagement). User retention and engagement increases with continuous improvements offered by microservices.

Organizations looking to maximize productivity, embrace agility and improve customer experience should look beyond yesterday’s monolithic Web applications and embrace microservices, whose loosely-coupled architectures speed development, testing, and deployment, accommodating today’s and tomorrow’s digital requirements.

# MICROSERVICES IN Fund-A-Cause:

## User-Authentication Service(Login):
This service allows only the authenticated users to login. It consumes the data from donor service and recipient service based on role through kafka and uses Mysql to store the data in database. It also publishes the data through kafka. This service sends a link to the mail specified by the user to reset the password if user forgets the password. End point is "authenticate".

## Donor Service: 
Donor service initially performs the registration functionality. It gets the username, email, password ,phone number and role of the donor. This data is published through kafka and uses mongodb to store the data. End point is "donor". This service consumes the data(authenticated) from user authentication service through kafka and can update the donor profile through update functionality implemented in the backend.

## Recipient Service: 
Recipient service initially performs the registration functionality. It gets the username, email, password ,phone number and role of the recipient. This data is published through kafka and uses mongodb to store the data. End point is "recipient". This service consumes the data(authenticated) from user authentication service through kafka and can update the recipient profile through update functionality implemented in the backend.

## Donation Service: 
Donation Service performs the acknowledgment of the donation from the donors. It receives the details of a donation for a particular cause involving a particular recipient from a specific donor through kafka and sends it back to the recommendation service which in turn stores it in its neo4j database.

## Notification Service:
Notification Service sends email, thanking the donor upon successful donation.

## Cause Service:
Cause service can save cause and conduct nlp search based on cause name. It has causeName, causeDescription, receiverId, donorId,location,timestamp and amount. This data is published through kafka and uses mongodb to store the data. The end point is "cause". 

## Recommendation service: 
This service recommends causes to a donor based on his/her past donations using the graph database i.e Neo4j . Here The relation exists between the donor, recipient and cause. Here while a donor or recipient registers or when a recipient creates a cause there corresponding nodes gets created in the graph. When donation occurs that time only relationship get created between that donor and recipient. We recommend causes using the reciverId which we get through the relationship. 


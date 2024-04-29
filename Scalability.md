## Why we need the Scaling?

If we have one application in your local and multiple users want to user our service in that case we can't provide our machine to users. So, we will deploy our code either in On-premises servers or Cloud to make that service available for the user. In case, application users/data count got increased we need to provide our service without compromising performance or stability. Essentially, it's about accommodating growth without breaking.

## What is servers?
A server is a type of computer or device that allows for the transformation of data. Its purpose is to fulfill requests from the client. A server delivers the information that your computer (the client) requests. Say you (the client) order food from Uber Eats (the server), which then delivers it to you. A request is made and an answer is delivered.

## What is On-Premises Server?
"On-prem" refers to private data centers that companies house in their own facilities and maintain themselves.

## What is Cloud?
Cloud refers to the public data centers which is maintained by some cloud providers like AWS, GCP, Azure etc. We want to pay for the services which we use.

## What is Data Centers?
Data Center is the place where we have more number of servers with High Network bandwidth, Security and Power.

## Types of Scaling

We have two types of scaling:

1. **Horizontal Scaling**
2. **Vertical Scaling**  

## Horizontal Scaling:
Horizontal Scaling is **increasing the number of computers**

## Vertical Scaling:
Vertical Scaling is **increasing the processing power of single computer** [ i.e RAM, Storage ]

## Difference between Horizontal Scaling and Vertical Scaling

Horizontal Scaling | Vertical Scaling
-- | --
Load Balancing required to switching between multiple machines | Not required any Load Balancers
RESILIENT [ Even one machine fails we can route users to other available machines ] | Single Point of Failure [ i.e If power outage or any disaster we can't route the user to another machine ]
Network Calls [ Remote processing calls ] | Inter Process communication [ Calls will happen internally which is fast ]
Data Inconsistency | Consistent [ The data is going to be available in the single machine ]
Scales well [ We can able to increase more number of machines ] | Hardware Limit [ We can't extend the RAM / Storage after some limit in a single server ]

<br>

<img width="533" alt="image" src="https://github.com/Muthukrishnan1604/System_Design/assets/72067189/1c540d17-e0f7-43b7-a664-9fa8a45f4c5a">

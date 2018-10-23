1.	Track energy - Track consumption of water, gas and electricity. We should be able extend to capture other type of energies as well (e.g., fuel for vehicles). Apart from storing the consumption and time interval, also look into possibilities of capturing additional attributes for each type and extend it with ease.

Solution Proposal:

Request handler service can be a designed as HA microservice. This can intercept the user request ( REST API) and push the request to different Queue based on energy source type. Kafka can be a good choice here. Each energy source data can be put in separate topics and further it can be partitioned into different partition to achieve parallelism. 

Each of the energy consumption tracker application can be designed as independent microservices. These can be deployed on containerized environment like Docker, Kubernetes, AWS Lambda etc.  

They can scale independently based on the load of the service. Data can be stored in some timeseries NOSQL Database like Cassandra. 

We can use some distributed cache like Gemfire, Hazelcast to increase the application performance.

 

2.	Sustainability goals - Build a construct to provide an ability for users to capture sustainability goals, such
as use x amount of alternate energy (wind or solar), cut down the usage by x, shift usage of certain energy
to a non-peak time (e.g., running washing machine).

Solution Proposal:

Sample solution is developed as spring boot application. It supports a CRUD API operation on save/query/update/delete Electricity consumption for a meterId assigned to a user.


3.	Savings - Based on goals, project savings ahead of time as well compute them for every given timeframe.

Solution Proposal:

For real time data analysis we can use some batch streaming framework like spark to analyse the data and show some statistics to the user.


4. Suggest goals - Design a mechanism to suggest goals so that folks can pick from existing goals/template
and tweak if needed to create their own.



Solution Proposal:

User Profile database can be created. User can set the goal of each energy resource in Database table. A separate microservice can handle this user interaction.

5. Other scenarios to keep in mind
Sustainability score - to build a score for every home
Badges - Provide badges or incentives for people when they achieve goals
Incentives - Provide incentives when people achieve certain goals

Solution Proposal:

Set of microservice can be designed which operate on the data collected monthly for each kind of service and compare the usage against configurable value. User with the matching criteria can be given badge. 


Evaluation Criteria Pay attention to the following for this exercise
For design 1. Scalable design 2. Data extensibility - ability to quickly extend attributes to consider additional
scenarios. 3. For all devices - build the application to scale into using any devices or integrate with third party
systems

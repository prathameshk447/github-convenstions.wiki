#                                                             Internship Learning
# what is API Gateway?
Ans-

-An API gateway manages incoming requests and routes them based on key factors such as request path, headers, and query parameters, among others. 

-It allows for efficient distribution of traffic and ensures proper load balancing among target endpoints.

-It manages all the endpoints and manage them to run on a common server port.

# why we need it?
Ans-

-It provides a single entry point and hides the complexities of services in the backend.

- The gateway handles routing requests to the appropriate services, aggregating data from multiple services, and applying policies consistently across all microservices. 

-Traffic control - Load balancing, caching, rate limiting, etc.

# how it can be used for routing?
Ans-

-When a client sends an API request, API Gateway first determines which stage to route the request to. 

-If the request explicitly matches a stage, API Gateway sends the request to that stage. If no stage fully matches the request, API Gateway sends the request to the default stage.
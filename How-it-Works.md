# Functions
![Function](https://github.com/quebic-source/quebic/blob/master/docs/digram-1.png)
First step is developer creates new function using cli or dashboard-ui. That request goes to quebic-manager. The request contains function name, runtime, event names which are going to listen and source file. After quebic-manager got the request, it stores the required details in manager database. Then it creates a docker-image from function's source and push into docker-registry.  Finally quebic-manager deploy function into kubernetes using the created image.


# Routing
Let’s discusses about routing. Developer can create route endpoint by mentioning url, request method, the event which going to fire and some request mapping configurations. All these routing rules are used inside ApiGateway.


# API Gateway - Function communication
![API Gateway - Function communication](https://github.com/quebic-source/quebic/blob/master/docs/digram-2.png)
Apigateway is the front-door for outside users. API Gateway contain all the routing rules which developer setup before.  The http-request coming which from outside is passed into specific request-handler according to routing rule. Then http-payload is transform into event-payload inside the request-handler according to request-mapping rules. Finally API Gateway  send the event to event-bus , All the functions whose listening for that event, able to get the message. Then process it.


# API Gateway - Synchronous Invocation
![Synchronous Invocation](https://github.com/quebic-source/quebic/blob/master/docs/digram-3.png)
By default API Gateway behave as synchronous http-interface.  When user send request API Gateway ,the request-handle keep awaiting the request until response come. Response must be received within the mentioned time-out period otherwise API Gateway send timeout error response to user.. The timeout period is mentioned when route endpoint create.


# API Gateway - Asynchronous Invocation
![Synchronous Invocation](https://github.com/quebic-source/quebic/blob/master/docs/digram-4.png)
Quebic also supports to API Gateway to act as asynchronous http-interface. you can do it by just setting async = true in route endpoint setting.

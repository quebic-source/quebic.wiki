![Synchronous Invocation](https://github.com/quebic-source/quebic/blob/master/docs/digram-4.png)
Quebic also supports to API Gateway to act as asynchronous http-interface. You can do it by just setting `async = true` in route endpoint setting.

After client send his request through the API Gateway, He immediately gets a reference id (request-id) to track the request. Then client can check the request by using that request-id from request-tracker endpoint of API Gateway, If function already completed the task  client will get the result of request, otherwise he will get request-still-processing message.

 ```
 <api-gateway>/request-tracker/{request-id}
 ```
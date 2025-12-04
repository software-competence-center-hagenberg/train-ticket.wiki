# Notes and changes to the Train Ticket system

## Different sources for source code
* Main repository: https://github.com/FudanSELab/train-ticket/
* Fault replication repository: https://github.com/FudanSELab/train-ticket-fault-replicate
* Faul replication replication package website: https://fudanselab.github.io/research/MSFaultEmpiricalStudy/

## All branches

### Changes and Adaptations
* In all Dockerfiles: Changed the Java image to JDK: "FROM openjdk:8-jre" to "FROM openjdk:8-jdk". Reason: we need a compiler for the OTEL extension
* Create multiple helper containers with software and files we need for running our experiment. (i.e. OTEL javaaggent with extension, EvoMaster, microservicecontroller, initial database data)
* Adapt/Create a new deployment yaml. Use the helper containers to copy the necessary files to the service containers.
  Add environment variables for the configuration of the OTEL agent. Add a command to execute the service, because the previous
  move/copy commands override the command specified in the container of the service.
* Open up the ports of all microservices to gather swagger information and to query the APIs directly
* Increase the validity of the authentication timeout (e.g. JWT, Session) to 48h, because EvoMaster has to run for a while

#### Instrumentation
* Reused an existing Prometheus deployment for monitoring the whole cluster and the individual Java services. (localhost:30003)
* Reused a Jaeger deployment. (localhost:32688)
* We use our own OTEL agent for instrumentation.
* The OTEL agents send their traces to our own OTEL collector.
* The OTEL agents send their traces to the Jaeger deployment.
* The OTEL agents expose a metric endpoint, which is scraped by the Prometheus instance. (localhost:30003)
* The individual Java services write their logs to a local file in their container (./app.logs).

## Master Branch

* Update Python packages of "ts-avatar-service" because building the image with the old versions threw an error.
* In "ts-consign-price-service" in application.yml set "ddl-auto: create-drop" from "ddl-auto: update", because the database contained too many entries otherwise. (This violated a unique constraint, which left the service in a restart-loop).
* In ./hack/deploy/utils.sh in the function "deploy_tt_mysql_all_in_one": changed variable "tsMysqlName" from "tsdb" to "ts-db". Otherwise, the script for resetting the deployment won't be able to delete these databases.

## Error Branches
* The fault replication git repository [Github](https://github.com/FudanSELab/train-ticket-fault-replicate#trainticket-replicated-fault-description) / [replication package](https://fudanselab.github.io/research/MSFaultEmpiricalStudy/) only uses docker-compose files, although the replication package website claims that it should contain a kubernetes deployment. Adapted the kubernetes files from the [main repository](https://github.com/FudanSELab/train-ticket/) to enable a kubernetes deployment.


### Bug: Collect ticket issued by `ts-order-other-service`
There probably exists a bug when trying to collect a ticket from e.g. Shanghai to Nan Jing (Trip ID: Z1234).
Affected tickets (other tickets might be affected too) (probably all tickets handled by ts-order-other-service):
* Shang Hai to Nan Jing (Trip ID: Z1234)
* Nan Jing to Shang Hai (Trip ID: Z1236)
* Shang Hai to Tai Yuan (Trip ID: T1235)

Steps to reproduce:
1. Go to **Flow One - Ticket Reserve**
2. Book a ticket from Shang Hai to Tai Yuan, train type "Others" or "All"
3. Confirm and pay the ticket
4. Collect the ticket. Expected: The order ID gets propagated to the next input field. Actual: Nothing happens,
   an HTTP 500 code shows in the network console. Services: UI -> ts-execute-service -> ts-order-other-service. Root cause: modifyOrder() in OrderOtherServiceImpl does not find the order
   with the given ID.

This bug may exist in all fault branches of Train Ticket.

Confirmed existence: ts-error-F1, ts-error-F2, ts-error-F4, ts-error-F6, ts-error-F7, ts-error-F8, ts-error-F9, ts-error-F10, ts-error-F11, ts-error-F12, ts-error-F13, ts-error-F14, ts-error-F15, ts-error-F16, ts-error-F17, ts-error-F18, ts-error-F19, ts-error-F20, ts-error-F21, ts-error-F22
Unconfirmed: ts-error-F3 (blocked by added failure)
Not present: ts-error-F5

### Unexpected behaviour: At the contact / food selection stage, when booking tickets for trains starting with T or Z ids, an alert pops up
Confirmed: ts-error-F8
Fixed in: ts-error-F1, ts-error-F2, ts-error-F3, ts-error-F4, ts-error-F5, ts-error-F6, ts-error-F9, ts-error-F18, ts-error-F19, ts-error-F20, ts-error-F21, ts-error-F22

## Individual branches
### ts-error-F1
#### Original fault description
> Industrial fault description:
>
> F1 is a fault that occurs in using asynchronous tasks in a single request, when we send messages asynchronously without message sequence control.
> Suppose we have Event A and Event B in a request, while Event A always processes and returns earlier than Event B.
> But sometimes, due to some specific reasons, Event A processes and returns later than Event B.
> Then F1 will occur.
>
>
> TrainTicket replicated fault description:
>
> In ticket-cancellation logic of the TrainTicket system, we have two major events: [Drawback Money] and [Reset Order Status].
> If the user decided to cancel an order, the Ticket-Cancel-Service firstly call Inside-Payment-Service to drawback money.
> Then Inside-Payment-Service call Order-Service to set the order status to CANCELLING.
> Then the system refunds the money to user.
> After that, the Cancel-Service call Order-Service set the order status to CANCEL.
> Then the whole cancel process is done.
> In our fault reproduction, we made a random delay in event [Drawback Money] to simulate the situation of network congestion.
> In this case, the event [Reset Order Stauts] will complete before [Drawback Money], then the fault occurs.
>
>
> Failure Triggering Usage Steps:
> 1. Log in and make sure that there is at least one ticket order that fits the following:
     (1) The train number starts with Z or K.
     (2) The order status is PAID.
> 2. Click [Flow Two - Ticket Cancel & Ticket Change].
> 3. Click [Refresh Orders].
> 4. Select the order mentioned above and click [Cancel Order].
> 5. Click [Confirm Cancel].
> 6. You will get result of cancel. If you get SUCCESS, it means the fault does not occur.
     >    If you get WRONG, it means the fault occurs, and you will see the exception logs on the server console.
>
>
> Failure Triggering Test Case:
>
> There is only one test case in ts-ui-test, named [TestFlowTwoCancel.java].
> Just run it and it will do as failure triggering usage steps mentioned above.


#### Notes

The description states that there is a random delay during [Drawback Money]. This functionality is implemented in
`AsyncTask` of `ts-cancel-service` and looks like this:

`````java
// Start of method drawBackMoneyForOrderCancel
double op = new Random().nextDouble();
if(op < 1.0){
        System.out.println("[Cancel Order Service] Delay Process，Wrong Cancel Process");
  Thread.sleep(8000);
} else {
        System.out.println("[Cancel Order Service] Normal Process，Normal Cancel Process");
}
// Actual functionality of method ...
// ...
`````

In order to assure that `AsyncTask` of `ts-cancel-service` is the only place where deliberate delays are introduced, we
searched for `Thread.sleep` and `sleep` in all source code files in this branch. Apart from hits in the test classes only
`AsyncTask` of `ts-cancel-service` introduces delays.

Although the above code snippet introduces delay, it does not do this at random. In fact, it always causes a delay, because
`op < 1.0` always evaluates to `true`, because `new Random().nextDouble()` produces random doubles in the range of
0.0 (inclusive) and 1.0 (exclusive).

To introduce a random 50:50 chance for either success or failure, we adapted the implementation with `new Random().nextBoolean()`.

Apart from this, the failure can be triggered as described.


### ts-error-F2
#### Original fault description
> Industrial fault description:
>
> F2 is a fault that multiple messages are displayed in wrong order.
> Sometimes we send many requests at a short time.
> However, these requests may returns at a different order with the origin.
> If we display the information without checking the order of these requests, wrong information may be shown on the screen.
> Then this kind of fault occurs.
>
>
> TrainTicket replicated fault description:
>
> In TrainTicket system, every request for ticket-reservation has a random delay to simulate the unstable network condition.
> If a user send multiple requests for ticket-reservation at a short time, the order of the result may be wrong due to the random delay.
> Then this fault occurs.
>
>
> 1. Login
> 2. Search for a ticket using the following info:
     > Starting Place: Shang Hai
     > Terminal Place: Su Zhou
     > Date: After today
     > Train Type: GaoTie DongChe
> 3. Click [Booking]
> 4. Click [Refresh Contacts]
     > Select one of the Contacts and click [Select]
> 5. Click [Confirm Ticket]
     > You may try some more times if you get a "Success". If the fault occurs, you will get an [Error] and you
     > will see the exception logs in console.
>
> ### Tip
> In order to simplify the process of log collection, we add a service name click-twice.
> If you click [Confirm Ticket], a request will be sent to click-twice, and this service will send two
> request to ticket-preserve asynchronous. In some cases the fault will occurs.
>
> ### How the fault occurs
> 1. In [ts-preserve-service] -> [PreserController], a var named [statusBean] will save the unfinished request.
> 2. In [ts-preserve-service] -> [PreserviceImpl] -> [preserve], a random delay is added at the beginning of this method.
> 3. For a user who send 2 requests to [ts-preservice-service] in a short time, the 2nd request may be finished early before the first one due to the random delay.
     >    In such situation, the system will found that this user has a non-Finished request which should be finished before the 2nd request.
     >    Then the exception will be thrown.

#### Notes
The reproduction works as described. However, the original implementation of `click-twice` does not send back the result the front end
expects. Therefore, the ticket booking workflow can not be continued after a successful confirmation. To allow continuing
the process, we adapted the return type of the controller `ClickController` to the correct type.

This branch introduces a new object `OrderTicketsInfoPlus` which is needed in some endpoints. This new object consists of 
fields for `loginId`, `loginToken` and an `OrderTicketsInfo` object. It is solely used in ts-click-twice and ts-preserve-service 
to pass on the loginId. It is not quite clear, why this new object is really needed, because in the 'error-free' version, 
`loginId` and `loginToken` are passed as cookies.

There seems to be some mismatch between description and actual behaviour. The description states that there is a problem with
displaying the reservation id. Example scenario:
1. Reservations A and B are issued with little to no delay in this order.
2. Due to random delay during processing the reservations, B finishes before A does.
3. In the frontend the reservation id of B is displayed although the id of A should be displayed.

Actual behaviour:
1. Reservations A and B are issued with little to no delay in this order.
2. Due to random delay during processing the reservations, B finishes before A does.
3. Execution of A is aborted.



### ts-error-F3
#### Original fault description

> ### Industrial fault description:
>
> F3 is a fault which occurs when the microservice is not properly configured.
> If a micorservice is implemented by Java and using Docker as container, JVM and Docker configuration is needed.
> However, JVM and Docker both have same configuration such as memory limit and cpu limit, while configuration in JVM and configuration in Docker influences each other.
> If these configuration is not properly set, the microservice will have some unexpected behavior.
>
>
>
> TrainTicket replicated fault description:
>
> In the reproduction of F3, we mis-configured some microservice such that the JVM memory limit is bigger than the Docker memory limit.
> In this case, if the requests occupy too much memory, the JVM process will be killed, leading to the microservices unavailable periodly.
> Then the fault occurs.
>
> ### Failure Triggering Usage Steps:
>
> 1. Log in.
> 2. Input "Shang Hai" in the start station and input "Su Zhou" in the end station.
> 2. Select date and click [Search]. Remeber to select high-speed train.
> 4. After a few seconds, it will alert [error].
>
> Failure Triggering Test Case:
>
> There are two test cases in ts-ui-test, named [TestFlowKill] and [TestFlowOOM].
> Just run [TestFlowKill] and it will do as failure triggering usage steps mentioned above.
>
> Note:
> Every time you run it, order service crashes.
> Thus, you need to wait for the order service to restart if you want to run it one more time.
> Otherwise "Connection refused" will be printed in the terminal.

#### Notes

The failure happens as described after a few tries. The original description already states that the authors misconfigured
multiple services. The services are:

| Service                | Endpoint                     | Chance of failure |
|------------------------|------------------------------|-------------------|
| ts-train-service       | retrieve                     | 20%               |
| ts-basic-service       | queryForTravel               | 30%               |
| ts-order-service       | getTicketListByDateAndTripId | 100%              |
| ts-order-other-service | getTicketListByDateAndTripId | 100%              |



The misconfiguration of the services triggers with a certain randomness. Not every execution of the original fault
replication steps leads to a failure of `ts-order-service`, because `ts-order-service` depends on a successful call to
`ts-basic-service`.


### ts-error-F4
#### Original fault description
> Industrial fault description:
>
> F4 is fault of SSL offloading which leads to the response time for some requests is very long.
>
>
> TrainTicket replicated fault description:
>
> In TrainTicket system, we apply SSL to every microservice.
> When we send requests about some complex logic, we will find that the response time is very long.
> In this scenario, the faults occurs.
>
> Failure Triggering Usage Steps:
>
> 1. Log in.
> 2. Click [Flow One - Ticket Reserve].
> 3. Select date and click [Search].
> 4. Select one Train-Number and click [Book].
> 5. Select one contacts and click [Select].
> 6. Click [Confirm Ticket].
> 7. Click [Pay].
> 8. If the result returns after an acceptable time period, it is succeeded.
     >    But if the response time is very long, then it fails and the fault occurs.
>
>
> Failure Triggering Test Case:
>
> There is only one test case in ts-ui-test, named [TestFlowOne.java].
> Just run it and it will do as failure triggering usage steps mentioned above.
>

#### Notes
At least on the local deployment (WSL, docker desktop, minikube, 14 cores, 64GB RAM) the whole system or at least the
ticket booking process does not seem really fast. Hence, without measuring the time between individual actions and comparing
them to the same actions in the non-ssl version, the described failure can not be confirmed just by following the steps
above.

The implementation does use ssl in every service.



### ts-error-F5
> ## Industrial fault description:
>
> F5 is such kind of fault which is caused by the resource competition of multiple requests. Sometimes a microservice
> has its maximum number of connections by using thread pool. Suppose we have 3 services, A, B, C. A and B both call C
> for some specific information. If A send some requests to C, but before that B has sent some requests to C and these
> requests are too complex to process at a short time, then the requests from A must wait until the requests from B
> completed, leading to a timeout exception.
>
>
> ## TrainTicket replicated fault description:
> We implemented this fault in **Basic-Info-Service**. We use asynchronous tasks in Basic-Info-Service
> to collect tickets information. Then we use the thread pool which is needed for the implementation of asynchronous tasks
> as microservice resource. We send many requests at a short period of time and if the thread number is equal or exceeds the
> max-thread-pool-size, the fault will occur.
>
> ## Triggering the failure (via click-twice-service)
> 1. http://localhost:30078/click/occupy
> 2. Visit this address in another explorer tab quickly.
     >    http://localhost:30078/click/auto
> 3. See the console, you will see some exception, fix it.


#### Notes
There is no `Basic-Info-Service` however, there are two other production services which have a (too) small threadpool
configuration:

| Service                 | Endpoint        | Core pool size | Max pool size | Blockingqueue capacity | Timeout                           |
|-------------------------|-----------------|----------------|---------------|------------------------|-----------------------------------|
| ticketinfo-service      | /queryForTravel | 2              | 3             | 10                     | 20s                               |
| inside-payment-service  | /pay /drawBack  | 1              | 1             | 1                      | 5s (for drawback), else unlimited |


The endpoint of ticketinfo-service should return some JSON, but it should also return null when called too fast, too often.
The endpoints of inside-payment-service return a boolean. The fault occurs when the service returns false, although it should have returned true.

To trigger the failure of `ticketinfo-service` it is sufficient to call `http://localhost:30078/click/occupy`. This
triggers the following chain of calls five times:

`ts-travel-plan-service` -> `ts-route-plan-service` -> `ts-travel2-service` -> `ts-ticketinfo-service` -> `ts-basic-service`

The last service `ts-basic-service` is important, because it introduces a delay of 10 seconds. Hence, the five requests,
which are sent by `click-twice-service` quasi at the same time, are enough to cause the failure, because the last of the
five requests has to wait at least for 20 seconds. In `ts-travel-plan-service`, `ts-route-plan-service` and `ts-travel2-service`
stacktraces from the exceptions show up in the logs.

Calling `http://localhost:30078/click/auto` triggers the same call chain from above once. Calling this endpoint in fast
succession also causes the failure from above.


### ts-error-F6

#### Original fault description
> A service is slowing down and returns error finally.
> Endless recursive requests of a microservice are caused by SQL errors of another dependent microservice.
>
>
> ## TrainTicket replicated fault description:
>
> In out train ticket system, we replicate this fault in voucher service.
> The SQL arg in voucher service is something wrong, make the request fail.
> When the request is fail, the host service will send another request.
> After many retries, we will receive a timeout error finally.
>
>
> ## Failure Triggering Usage Steps:
> The fault occurs when trying to cancel a ticket(normal ticket which is paid and not collected).
>
> 1. Log in.
> 2. Click [Flow Two - Ticket Cancel & Ticket Change].
> 3. Click [Refresh Orders].
> 4. Select the order mentioned above and click [Cancel Order].
> 5. Click [Confirm Cancel].
> 6. You will receive a timeout.
>

#### Notes
The ticket has to have a trip id starting with Z, K or T (e.g. a trip from Shang Hai to Nan Jing).
`ts-cancel-service` will retry for 10 times before throwing an exception. Note that the status of the canceled ticket
is not updated in the UI. Hence, one has to click `Refresh Orders` again. `ts-voucher-service` does not produce any logs
during this process.

A faulty SQL DELETE statement in `ts-voucher-service` (the query references the column 'voucherId', the correct name is 'voucher_id') causes the request to ts-voucher-service to fail constantly (Note: although the called POST endpoint is named 'getVoucher' it actually is a DELETE operation). When the request fails, which it always does, `ts-cancel-service` retries the request after a five second sleep for ten times. After that it throws a generic exception. It is debateable if the usage of the term 'timeout' is appropriate here, because there is no timeout involved.


### ts-error-F7
#### Original fault description
> F7 is a fault which occurs in a third-party service and then leads to a failure.
> We always need to call a microservice that maintained by a third-party or company.
> Sometimes the response from the microservice maintained by others may be timeout and returns nothing, or even return wrong information.
> Then this kind of fault occurs.
>
> ### TrainTicket replicated fault description:
>
> In TrainTicket system, if the user want to buy a ticket but the balance is not enough, the system will call a third-party service implemented by Node.js to get the ticket money.
> Sometimes there will be a delay in this third-party service, then the timeout will be triggered and the fault occurs.
>
> ### Fault Reproduce Steps #
> Failure Triggering Usage Steps:
>
> 1. Log in.
> 2. Select date and click [Search]. Remember to select [Others].
> 3. Select one Train-Number and click [Book].
> 4. Select one contacts and click [Select].
> 5. Click [Confirm Ticket] and wait for the [SUCCESS] alert.
> 6. Click pay for the ticket and wait for the result.
     >    If no fault occurs, you will receive [SUCCESS].
     >    If the fault occurs, you will receive [Pay Error] and see the exception logs in server console.

#### Notes
The error can be seen in traces of `ts-inside-payment-service`

The description implies that there is a certain chance that the third party service has a delay or not. However, this is not reflected by the implementation.
#### Actual implementation:
1. `ts-inside-payment-service` sends a request to the "external service" with: http://ts-rest-external-service:16100/greet and gives the request two seconds to complete.
2. In `ts-rest-external-service` the request is always handled after a delay of two seconds therefore, it is impossible that the request will be completed in the two-second timeframe specified by `ts-inside-payment-service`.
3. `ts-inside-payment-service` contains commented out code, which randomly selects either a two or six second timeout for
   the request to the external service. While this allows the request to finish successfully, this behaviour still does not
   conform to the description, because `ts-rest-external-service` always has a delay of two seconds and not a random chance
   for a delay.

##### Other observations:
* `ts-inside-payment-service` contains a path during request handling where `ts-inside-payment-service` gets called again. However, this path can not be reached in this version of Train Ticket and the call also has no further effects on any of the two services.
* The original docker-compose.yml creates six replicas of `ts-rest-external-service`, which seem superfluous, because this service should not crash under normal circumstances.


##### Adapted implementation:
In order to respect the described chance for success or failure, I adapted the implementation of `ts-rest-external-service`:
* `ts-rest-external-service`: Added a random delay between 1.5 and 2.5 seconds.
* Did not adapt or activate code in `ts-inside-payment-service`, because these changes do not conform to the description.

##### Other changes:
* The kubernetes deployment only spawns one instance of `ts-rest-external-service`.




### ts-error-F8
#### Original fault description:
> This fault is caused by the error of redis in the operation of getting the saved key/token.
The microservice always save some key/token to redis.
However, sometimes the developer may made a mistake and the program may be mis-implemented.
In such case, the key/token may be wrongly read and deliver a missing/wrong key/token to other microservice, leading to an fault.
>
> TrainTicket replicated fault description:
>
> We have two types of users in TrainTicket system: normal user and VIP user.
> Compared to the normal user, the VIP user has one more key/token to be used in ticket-booking process.
> However, when vip user is processing ticket-reservation logic, the key/token is missing when delivering.
> Then the fault occurs.
>
>
> Setup System:

>1. Use docker-compose to setup the TrainTicket system.
>2. Log in and make sure that there is at least one ticket order that fits the following:
    >   (1) The train number is start with Z or K.
    >   (2) The order status is PAID.
>
>
>Failure Triggering Usage Steps:
>
>1. Log in with the vip username "vip_microservices@163.com" and password "DefaultPassword".
>2. Click [Flow Two - Ticket Cancel & Ticket Change].
>3. Click [Refresh Orders].
>4. Select the order mentioned above and click [Cancel Order].
>5. Click [Confirm Cancel].
>6. You will get error alert and see the exception logs on the server console.
>
>Failure Triggering Test Case:
>
>There are two test cases in ts-ui-test, named [TestFlowFail.java] and [TestFlowSuccess.java].
>Run [TestFlowFail.java] will reproduce the fault.
>Run [TestFlowSuccess.java] won't trigger the fault.

#### Notes

##### First attempt, source 'ts-error-redis-F8'
This is the first attempt of setting up this branch. 'ts-error-redis-F8' is the branch mentioned in the fault replication
GitHub repository. Based on the change history provided by git commits over different branches concerning *error-F8*
we identified `ts-cancel-service`, `ts-sso-service` and `ts-contacts-service` as the services relevant in for this error.
By comparing SHA256 hashes of the source code of these services, we are sure that the code of this error branch and the
code provided as a zip archive at https://fudanselab.github.io/research/MSFaultEmpiricalStudy/ are the same.

1. There is no user with username "vip_microservices@163.com" and password "DefaultPassword". There are just the normal
   logins for a normal user and the admin user. The class initializing this data is `initData`, located in the sources of
   `ts-sso-service`.
2. At least with the normal booking workflow it is impossible to create the scenario as described by setup step two,
   because selecting any train connection for further booking fails.
3. This fail is due to the implementation. In this step of the use case, the contacts-service should send the login token
   from the user to the sso-service for verification. However, the contacts-service always sends a string "null" to the
   sso-service, which then fails to verify this token.

Based on the implementation, the fault in this branch revolves around failing calls to any of these endpoints from contacts-service:
* /contacts/findContacts
* /contacts/delete

One way of triggering this fault is to try to book a ticket for any train. Trying to select any train connection for further booking steps will fail.

##### Second attempt, source 'ts-error-redis-F8-basic'
In the second attempt we use the branch 'ts-error-redis-F8-basic', because it is one version which contains a VIP user
in its initial setup and judging by its name, it should be the most basic version.

1. Login works as described, and orders are present.
2. To activate the builtin fault, one has to revert a change made in a git commit. (See original code snippet below)
3. When trying to cancel **any** ticket with the VIP user on the website, there is no info indicating that the request
   failed. The response code (code 200) or response body does not indicate any failure. In the backend an
   exception leading to a stacktrace in `ts-cancel-service` is thrown.
4. As stated in the previous point, the failure happens not only with trains starting with 'Z' or 'K' but also with other
   trains e.g. 'D'.
5. The description states that the VIP user has or needs to provide one additional token in order to proceed in the ticket
   booking process. This is wrong, because the relevant part of the original implementation in
   `ts-cancel-service:CancelController#cancelTicket()` looks like this:
`````java
Account account = result.getAccount();
if(account.getName().contains("VIP")){
        return cancelService.cancelOrder(info, loginToken, loginId);
}else{
        return cancelService.cancelOrder(info, loginToken, loginId);
}
`````
To activate the fault the `loginToken` in the true-branch has to be replaced with something else e.g. `loginId`. We
know this, because there is a git commit, which fixes the implemented fault with this change. With this knowledge it is
clear why the failure happens with other trains than 'Z' or 'K'. The implemented fault does not distinguish between
the train types.

#### Adaptations
In `ts-cancel-service:CancelController#cancelTicket()` changed snippet:
`````java
Account account = result.getAccount();
if(account.getName().contains("VIP")){
        return cancelService.cancelOrder(info, loginToken, loginId);
}else{
        return cancelService.cancelOrder(info, loginToken, loginId);
}
`````
To:
`````java
Account account = result.getAccount();
if(account.getName().contains("VIP")){
        return cancelService.cancelOrder(info, "Deliberately missing token", loginId);
}else{
        return cancelService.cancelOrder(info, loginToken, loginId);
}
`````

### ts-error-F9

#### Original fault description
> There is a Right To Left (RTL) display error for UI words.
> There is a CSS display style error in bi-directional.
>
>
> TrainTicket replicated fault description:
>
> Fault occurs when convert from LTR to RTL in Login Block.
>
> Setup System:
>
> 1. Use docker-compose to setup the TrainTicket system.
>
>
> Failure Triggering Usage Steps:
>
> Click the [RTL] button at the top of the page and you will see the typographical fault.

#### Notes
It is hard to tell where the actual fault is, because on the entire page there are multiple places which could be
considered as faulty e.g. on the page `Flow One - Ticket Reserve`:
1. Login indicator: one time it shows as `== Login User ID4d2a46c7-71cb-4cf1-b5bb-b68406d9da6f` (probably the described
   fault). The other time it shows as `Login User ID == 4d2a46c7-71cb-4cf1-b5bb-b68406d9da6f`
2. On the entire page the section headings switch from flushed left to flushed right when pressing the button
   `Convert To RTL/LTR`.
3. In `Ticket Reserve Step 3 - Select Contacts`: The label of the `Need Food` checkbox is partially hidden by the checkbox.

This fault is different to the other faults, because this fault is a pure (CSS) style issue which has no connection to the
backend services.


### ts-error-F10

#### Original description (ts-error-logic-F10)
> F10 is simply a normal logic fault in one business process.
> This kind of fault occurs due to the defects in the implementation of a business process.
>
>
>
> train_ticket replicated fault description:
>
> In our Train Ticket System, the name and the ID Card number is required for booking a ticket.
> In our society, one ID card number only mapping one name.
> Thus, if two user input two distinct name but the document number is same, one of the user must be rejected.
> In our system, if one  document number has been occupied by one name, another user inputs the same document number but
> another name, he/she still successfully gets a ticket.
> In this scenario, a logic fault like F10 occurs.
>
>
> Fault reproduction:
> 1. Log in
> 2. Select date and click [Search]. Remeber to select [Others]
> 3. Select one Train-Number and click [Book].
> 4. At the first time you refresh contacts list, the list is empty.
     >    Input a new contact info and click [Select]
> 5. Click [Confirm Ticket] and wait for the SUCCESS alert.
> 6. At the second time you refresh contacts list, the list has one contact.
     >    Input a new contact info with the same document number with the first time and click [Select]
> 7. Click [Confirm Ticket] and wait for the ERROR alert.
> 8. At the third time you refresh contacts list, the list has two contact.
     >    Input a new contact info with the same document number with the first time and click [Select]
> 9. Click [Confirm Ticket] and wait for the ERROR alert.


#### Original description (ts-error-normal-F10)
>Reproduce Process:
>    1. Login
>    2. Search for "Nan Jing" and "Other"
>    3. Add a new contacts with a new  document number. And click "confirm tickets"
>    4. Add another new contacts with a different name and same document number. And click "confirm tickets"
>    5. Add another new contacts with a different name and same document number. And click "confirm tickets"
>    6. Only ticket in Step.3 should success and Step4&5 fail because of the duplicate document Number.
        >       But Step4&5 success, this is a fault.
>    7. Find out why and fix it.

#### Notes
1. The code or git branch used in this fault is not the one mentioned in the [fault replication repository](https://github.com/FudanSELab/train-ticket-Fault-replicate#f10-ts-error-logic-F10)
   The repository states that **ts-error-logic-F10** should be the correct branch but the code in this branch does not show the expected behaviour.
2. The probably correct branch and code is **ts-error-normal-F10** in the fault replication repository, which is most likely contained in the
   corresponding zip package at https://fudanselab.github.io/research/MSFaultEmpiricalStudy/ (at least the contents of `PreserveOtherServiceImpl`, which is the root cause of the injected error, are identical).

#### Adapted implementation
There is no need to adapt the implementation because the application allows duplicate document ids.
To deactivate this fault the following lines in ``PreserveOtherServiceImpl`` have to be commented in / activated:

```java
/**********If user create a contact with duplicate ID，throw exception***********/
if(oti.getIsCreateContacts().equals("true") && addContactsResult.isExists() == true){
        throw new RuntimeException("[Normal Error] Reproduction Of Error Normal");
}
```

Beware that these are the only lines which have to be commented in / activated, although there are further sections of
commented out code in this file, which might look like they have to be active too.

#### Thoughts
Thinking about the fault, I would expect the application to throw an exception/error when someone creates a contact info
with a duplicate document number. Hence, the actual fault happens when no exception is thrown i.e., when the system does
not prevent duplicate document ids. The description of (ts-error-normal-F10) hints at this behaviour. But in combination
with the other descriptions, there is room for interpretation.


### ts-error-F11
#### Original description

> F11 is a fault due to the lack of sequence control.
> Note that such a fault may not always occur, making  it difficult to analyze.
> Sometimes if a return value is too far from the normal value, the microsevice will recheck the correctness of the value and correct it.
> But this process does not always happen, making the result sometimes wrong but sometimes right.
>
>
>
> TrainTicket replicated fault description:
>
> In TrainTicket system, there are two microservices set the same value in the database in order cancellation process.
> Due to the lack of control like F1, the two microservices may set the value in a wrong sequence.
> However, the second microservice that set the value may recheck the value and correct the value.
> The recheck process does not always happen.
> If two microservices set the value in a wrong sequence but the recheck process does not executed, this fault occurs.
>
>
#### Original reproduction steps:

> Setup System:
>
> 1. Use docker-compose to setup the TrainTicket system.
> 2. Log in and make sure that there is at least one ticket order that fits the following:
     >    (1) The train number is start with Z or K
     >    (2) The order status is PAID
>
>
> Failure Triggering Usage Steps:
>
> 1. Log in.
> 2. Click [Flow Two - Ticket Cancel & Ticket Change].
> 3. Click [Refresh Orders].
> 4. Select the order mentioned above and click [Cancel Order].
> 5. Click [Confirm Cancel].
> 6. You will get result of cancel. If you get [SUCCESS] means the fault do not occur.
     >    If you get [Error] alert, that means the fault occurs, and you will see the exception logs on the server console.

Mostly works as expected. The involved microservices are ts-cancel-service, ts-inside-payment-service
and ts-order-other-service. 
The erroneous workflow consists of the following steps (according to original code comments). All actions start from
ts-cancel-service.CancelServiceImpl#CancelOrder():
1. ts-cancel-service persists the order status to "CANCELING" with an async call to ts-order-other-service in line 130. This call 
has a 40% chance to have a delay of four seconds.
2. Line 133 ts-cancel-service draw back / refund the money with an async call to ts-inside-payment-service. This call has a fixed
delay of two seconds. In ts-inside-payment-service.InsidePaymentServiceImpl#drawBack() the order status is set and 
persisted to "CANCEL". Starting from line 272 in InsidePaymentServiceImpl#drawBack() there also is some code which looks like the recheck functionality mentioned
in the original description. However, this functionality is never executed because a boolean variable prevents it. In the
context where this call is made, it always returns "true". This variable has to be set with a call to an endpoint defined in InsidePaymentController (openRecheck / closeRecheck)
3. In ts-cancel-service get and check the status of the order. If it is "CANCELING", then the order status is wrong, else
a correct order status is assumed. If the order status is wrong, the method throws an exception, else it returns normally.

As stated in the original description, it is correct that the cancel call will fail sometimes. However, it is not correct
that the second microservice involved (ts-inside-payment-service) will sometimes try to correct the order status.



### ts-error-F12
#### Original description


### Original description (from branch ts-error-process-seq-status(chance)-F12)
> Industrial fault description:
>
> F12 is one kind of faults that occurs due to the specific status of some microservice.
> The word "status" has a wide range of meanings, for example, a global value in one microservice.
> If a microservice is in some specific "status", the fault occurs.
> This kind of faults only occurs in some specific status of a microservice.
> Because the fault only occurs in specific status, when we analyze the root cause of the microservice, we must combine the microservice status.
>
>
> TrainTicket replicated fault description:
>
> We have two specific status in Order-Service: locked station and thread-pool size.
> If the admin is operating the orders between two stations, such two stations will be added to the locked station list.
> And the thread-pool is used for Order-Service to do some asynchronous tasks.
> If the user want to cancel a order whose start station or terminal station is in the locked station list, the request will be rejected.
> Then the fault occurs.


### Original fault replication (from branch ts-error-process-seq-status(chance)-F12)
> Setup System:
>
> 1. Use docker-compose to setup the TrainTicket system.
> 2. Log in and make sure that there is at least one ticket order that fits the following:
     >    (1) The train number is start with Z or K.
     >    (2) The order status is PAID.
>
>
> Failure Triggering Usage Steps:
>
> 1. Click [Admin Management] and login with admin account. (Username: adminroot ; Password: adminroot)
> 2. Enter "Shang Hai" and "Nan Jing" into the two input box at the upper right part of page.
> 3. Click [Search And Lock].
> 4. Return to the index page and login.
> 5. Click [Flow Two - Ticket Cancel & Ticket Change].
> 6. Click [All Orders Async].
> 7. Click [Refresh Orders].
> 8. Select the order mentioned above and click [Cancel Order].
> 9. You will get [Error] alert and see the exception logs on the server console.
>
>
> Failure Triggering Test Case:
>
> There are two test cases in ts-ui-test, named [TestFlowFail.java] and [TestFlowSuccess.java] .
> Run [TestFlowFail.java] will reproduce the fault.
> Run [TestFlowSuccess.java] won't trigger the fault.

#### Notes
1. In the second step of the failure reproduction process, enter "shanghai" and "nanjing" instead of "Shang Hai" and "Nan Jing"
   These are the internal IDs of these cities, which are used for checking if a station is locked.
2. There is a mismatch between the name of the branch and the name of the branch suggested by the descriptions in the repositories.
   The repositories suggest that **F12: ts-error-processes-seq-status(chance)-F12-Final** is the correct branch. Actually, the
   correct branch, which also represents the code contained in the zip package on https://fudanselab.github.io/research/MSFaultEmpiricalStudy/
   is **F12: ts-error-processes-seq-status(chance)-F12** (without 'Final').
3. There exists the possibility to trigger a second fault: when the stations which are blocked (step 2 of original failure reproduction)
   change during the short period when the cancelling of a ticket is processed, there is a mismatch between the blocked stations which triggers an error.
   However, it seems unlikely that this fault can be triggered by manual execution of the workflows.

#### Thoughts
Is this actually a fault?

### ts-error-F13


#### Original fault description:

> F13 is one kind of fault due to the wrong processing order of multiple requests.
> In a complex business process, we need send many requests in order to complete our business.
> However, if we send these requests in a short period of time(eg. fast click), these reqeusts may not be processed in order due to the transmission delay or some other reason.
> If the latter request needs the result of the previous request, such kind of fault like F13 will occur.
>
> TrainTicket replicated fault description:
>
> In TrainTicket system, if a user want to complete a ticket-booking process and a ticket-cancellation process, he/she will send many requests.
> These reqeusts includes login, searching for tickets, selecting contacts, confirming tickets, payment and comfirming cancellation.
> All these requests have a random delay to simulate the process delay.
> If the comfirming cancellation is already begun but the payment process is still not completed yet, this fault will occur.
>
>
> Fault Replicate:
> Visit http://10.141.212.21:12898/doErrorQueue/useAccount/sasdasdasdas@163.com/aaaaaaaa
> Sometimes it will success:
>     [Do Error Queue Complete No Exception]
> Sometime it will fail:
>     Whitelabel Error Page
>     This application has no explicit mapping for /error, so you are seeing this as a fallback.
>     Wed Jun 13 10:48:05 UTC 2018
>     There was an unexpected error (type=Internal Server Error, status=500).
>     [Error Queue]

####  Notes on original implementation
The `launcher-service` provided by the authors offers a simple way to execute a workflow of `login -> ticket_booking -> payment -> cancellation`.
The delays in the respective services are:
*  500ms for logging in via `ts-login-service` in AccountLoginServiceImpl
* 5000ms for paying for a ticket via `ts-inside-payment-service` in InsidePaymentController
*  500ms for canceling the ticket via `ts-cancel-service` in CancelServiceImpl

Although these are random wrt. that there is no specific reason why the delay in `ts-inside-payment-service` has to be
5000ms these are constant values even if `Thread.sleep(long)` gives no guarantees on the actual sleep time. Hence, the
provided description can be seen as misleading, because it suggests that there are random delays and that a call to
`launcher-service` sometimes fails and sometimes succeeds. Actually, sending single requests via `launcher-service`
always fails, because cancellation of the ticket is always finished before the payment is completed. Another
way to theoretically trigger a fault is to send multiple requests to `launcher-service` with the same account, which invalidates one
of the sessions, which prevents booking, paying and cancelling tickets. However, in the original implementation of `launcher-service`
this is not reported as an error.

The `launcher-service` reserves a ticket for a train with a `tripId` starting with `Z`, which should also be possible through
the user interface. However, this is not possible due to a change in `ts-preserve-other-service PreserveOtherServiceImpl#preserve()`,
which was likely made to make `launcher-service` work as expected. Originally, the service always generated a random orderId
but after the change it expects the orderId to be sent with the request. Since the user interface does not send the orderId
in the payload, the request fails. This also has an effect on the controller of this service. It expects an 
`OrderTicketsInfoWithOrderId` object instead of an `OrderTicketsInfo` object. These objects differ solely in an 
additional field 'orderId' which allows assigning a user-provided UUID to an order instead of a randomly generated one 
provided by the server. The `OrderTicketsInfoWithOrderId` object is used in ts-launcher to reserve a ticket with an UUID
which is generated by ts-launcher. This UUID is then used for triggering the race condition between cancelling and paying 
this ticket. However, the return value of the reservation process also exposes the UUID of the reservation; therefore, it
is not clear why this `OrderTicketsInfoWithOrderId` class is needed at all. 


#### Adaptations

* In `ts-launcher AsyncTask#sendOrderTicket()`: Adapted the date of the journey to always be one day in the future. Originally
  a fixed timestamp was used, which lies in the past now.
* In `ts-launcher LauncherServiceImpl#doErrorQueue()`: Changed return type to `String` to return details on the current error.
* In `ts-launcher LauncherServiceImpl#doErrorQueue()`: Treat invalid user sessions due to multiple logins of the same user as an error.
* In `ts-inside-payment-service InsidePaymentController#pay()`: Add 50:50 chance for any invocation of this method to have a delay of 5000ms.
* In `ts-preserve-other-service PreserveOtherServiceImpl#preserve()`: Generate a random orderId as fallback when no orderId is provided in the request.


### ts-error-F14


#### Original fault description
> Industrial fault description:
>
> The result of the Consumer Price Index (CPI) is wrong.
> There is a mistake in including the locked product in CPI calculation.
>
> TrainTicket replicated fault description:
>
> In our Train Ticket system, we replicate this fault in ticket price calculating.
> When calculating the second class seat price, the calculating process is wrong, leading to a fault.
>
>
> Fault replication:
>
> Setup System:
>
> 1. Use docker-compose to setup the TrainTicket system.
>
>
> Failure Triggering Usage Steps:
>
> 1. Log in.
> 2. Click [Flow One].
> 3. Search for ticket from Shang Hai to Su Zhou, train type is High Speed Rail.
> 4. You will found the price of second class seat is much higher, leading to a fault.


#### Notes
The correct way of calculating the ticket price is:

`price = distance * price_per_distance`

(The facto price_per_distance is different for comfort and economy class)

The factor `price_per_distance` can be configured by the application administrator. The comfort (first) and economy (second)
class tickets have different factors ranging from 0.2 to 0.7 for economy and 1.0 for comfort in the default configuration.
For one specific journey the factor for the comfort class is always higher than the factor for the economy class, leading to
the assertion:

`comfort_class_price > economy_class_price`


In the faulty implementation prices are calculated as:

`economy_class_price = distance`
`comfort_class_price = distance * comfort_price_per_distance`

The values for `comfort_price_per_distance` in the faulty implementation range from 0.8 to 1.3 (see ts-price-service: InitData).

| Train Type             | Price Per Distance |
|------------------------|--------------------|
| GaoTieOne, GaoTieTwo   | 1.3                |
| DongCheOne             | 1.2                |
| ZhiDa, TeKuai, KuaiSu  | 0.8                |

For the suggested journey from Shanghai to Su Zhou there are only trains of type GaoTieOne and GaoTieTwo, which makes it
difficult to spot the error without further domain knowledge, because the price of the comfort class ticket is still higher
than the economy class ticket. In order to clearly see the failure one has to search for tickets from **Shang Hai -> Nan Jing**
or vice versa. There the assertion `comfort_class_price > economy_class_price` does not hold for the train type ZhiDa.


Note on code source: Branch ts-error-F14 of fault replication git repo seems to be the version distributed as zip archive.



### ts-error-F15
#### Original fault description
> **industrial fault description**:
>
> Symptom：
>
> The data-synchronization job quits unexpectedly
>
> Root Cause：
>
> The spark actor is used for the configuration of actorSystem (part of Apache Spark) instead of the system actor
>
> **train_ticket replicated fault description**:
>
> Limit the post json size to 200 bytes in nginx.conf file.
> If user select the food and consign, the request body will exceed 200 bytes, and the request will be blocked by nginx
>
> **fault replicate steps**:
>
> setup system:
>
> - Use docker-compose to setup the Train-Ticket System.
>
> fault reproduce manually step:
>
> 1. Select [Flow One - Ticket Reserve]
> 2. Log in and select a data, Click [Search]
> 3. Select one searching results, click the [Booking] button
> 4. Select a contacts, check [Need Food], select [Station Food Stores] and select one food as you like
> 5. Check [Consign] and input the corresponding information, click [Select]
> 6. Click the [Confirm Ticket] in step4
> 5. You will get the alert which says "Preserve Failed"
>
> If you want to reserve ticket successfully, uncheck the [Need Food] and [Consign]

#### Notes

Works as described :)
Clarification: selecting either food or consigning exceeds the request limit. Selecting a traffic assurance does not
exceed the limit.




### ts-error-F16
#### Original fault description
>
> Industrial fault description:
>
> The file-uploading process fails.
> The "max-content-length" configuration of spray is only 2 Mb, not allowing to support to upload a big file.
>
>
> TrainTicket replicated fault description:
>
> Our system has the ability to add routes in batches. You can upload the file to add routes in batches.
> But the size of the permitted file is too small, sometimes your file will be rejected because of the size.
>
>
>
>
> Failure Triggering Usage Steps:
>
> 1. Open the Train-Ticket page and upload a file to add routes in batches whose size is more than 2MB.
> 2. You file will be rejected.


#### Notes

Works mostly as described. The default upload limit is 100Kb in `ts-admin-route-service: application.yml`, which causes an
HTML 500 error. There is a second upload limit of 1MB enforced by `ts-ui-dashboard`, the nginx webserver. This second
upload limit is the default for the nginx webserver.

In the top level of the project directory there is an example file, which can be used for testing. To test the file limit the existing entries
can be copied to inflate the file size. The file contains the following entries:

````csv
shanghai&taiyuan&shanghai,nanjing,shijiazhuang,taiyuan&0,350,1000,1300
shanghai&taiyuan&shanghai,nanjing,shijiazhuang,taiyuan&0,350,1000,1400
shanghai&taiyuan&shanghai,nanjing,shijiazhuang,taiyuan&0,350,1000,1500
shanghai&taiyuan&shanghai,nanjing,shijiazhuang,taiyuan&0,350,1000,1600
shanghai&taiyuan&shanghai,nanjing,shijiazhuang,taiyuan&0,350,1000,1700
````

The difference to the fault implemented in `ts-error-F15` lies in the location where the failure is triggered and
in the upload limit. In `ts-error-F15` the failure always triggers in `ts-ui-dashboard` (the nginx webserver), in
`ts-error-F16` it can be triggered by either `ts-ui-dashboard` or `ts-admin-route-service` depending on the file size.
In both error branches the request triggering the failure is a POST request.

| Error version | Upload limit | Targets                             | Enforced by               |
|---------------|--------------|-------------------------------------|---------------------------|
| ts-error-F15  | 200b         | ts-preserve & ts-preserve-other     | `ts-ui-dashboard`         |
| ts-error-F15  | 1Mb          | default limit applies to all routes | `ts-ui-dashboard`         |
| ts-error-F16  | 1Mb          | default limit applies to all routes | `ts-ui-dashboard`         |
| ts-error-F16  | 100Kb        | ts-admin-route-service              | `ts-admin-route-service`  |


### ts-error-F17
#### Original fault description

> **industrial fault description**:
>
> Symptom：
> The grid-loading process takes too much time
>
> Root Cause：
> Too many nested “select” and “from” clauses are in the constructed SQL statement
>
> **train_ticket replicated fault description**:
>
> To simulate the nested select clauses, one procedure of mysql to sleep 10s was created in ts-voucher-service.
> Since the front stage has a 5s limit of network request, the query of one order's voucher will be out of time.
>
> **fault replicate steps**:
>
> setup system:
>
> - Use docker-compose to setup the Train-Ticket System.
>
> fault reproduce manually step:
>
> 1. Click [Flow One - Ticket Reserve] and Log in
> 2. Click [Flow Three - Consign & Voucher]  and click [Refresh Orders] of [Step1:- View My Orders]
> 3. Select one order and click its [Print Voucher] button
> 4. You will get the "Timeout" alert


#### Notes
Works as described. After step four, none of the links on the website work anymore. To get back, one has to use the back
button of the browser. (Tried out on Firefox and Edge)

As mentioned in the original description, the failure is implemented with a user-defined SQL function which solely 
consists of a sleep statement. While the final effect, a delay, may be the same, the load profile of a long-running SQL 
query and a SQL sleep are quite different.

### ts-error-F18
#### Original fault description

> **industrial fault description**:
>
> Loading the product-analysis chart is erroneous
> Because one key of the returned JSON data for the UI chart includes the null value
>
> **train_ticket replicated fault description**:
>
> When user select a train which doesn't have train food, the return result of 'getFood' will be null.
> But the front stage should get the first item which represents trainfood of the result without check whether it's null.
>
> **fault replicate steps**:
>
> setup system:
>
> - Use docker-compose to setup the Train-Ticket System.
>
> fault reproduce manually step:
>
> 1. Log in
> 2. Change the [Terminal] Place to Tai Yuan in the [Ticket Booking] step
> 3. Select a date and the Train Type select [All], Click [Search]
> 4. There will be two searching results, click the [Booking] button of the first row whose Trip Id is [Z1234]
> 5. You will get the alert which says "Cannot read property '0' of null"

#### Notes
Works as described, the displayed error message ist *result.trainFoodList is null*. In the other branches, where
this error is not implemented, a different error message is displayed (something like: *Could not find tripId*)

This error only affects the selection of food meals ordered/consumed on the train. Ordering food at a station is still
valid.

Trains where the injected fault can be observed: ZhiDa, TeKuai

### ts-error-F19

####  Original fault description
>
> Industrial fault description:
>
> The price is displayed in an unexpectedly format.
> The product price is not formatted correctly in the French format.
>
>
> TrainTicket replicated fault description:
>
> When the user chooses to consign his packages and select the French format, the returned price is displayed in wrong format.
> The product price is not formatted correctly in the French format.
>
>
> Symptom:
> When the user chooses to consign his packages and select the French format, the returned
> price is displayed in wrong format
>
> ###Root Cause:
> The product price is not formatted correctly in the French format

#### Notes
Works as described. This error only appears when consigning, and it only changes the formatting i.e. changing
spaces, commas, points as delimiters and choosing a currency symbol. Hence, the monetary value stays the same no matter
the currency.

### ts-error-F20

#### Original fault description

> Industrial fault description:
>
> Nothing is returned upon workflow data request.
> The JBoss startup classpath parameter does not include the right DB2 jar package.
>
>
> TrainTicket replicated fault description:
>
> Many microservices share a same lib. This lib contains some basic data structure such as Enum of Order status.
> The value of same order status in different version is in different value.
> If some microservice use an old version lib but some use a new version lib, the fault will occur.

> Failure Triggering Usage Steps:
>
> 1. Log in.
> 2. Click [Flow Two - Ticket Cancel & Ticket Change].
> 3. Click [Refresh Orders].
> 4. Click [Cancel Order].
> 5. The number of money is [Error].



#### Notes:

Works as mostly as described. The order which will be cancelled has to be paid first in order for the failure to show.

### ts-error-F21
#### Original fault description
> **industrial fault description**:
>
> Symptom：
> JAWS (a screen reader) misses reading some elements
> Root Cause：
> The “aria-labeled-by” element for accessibility cannot be located by the JAWS
>
> **train_ticket replicated fault description**:
>
> Just add the aria label in the login module.
> There are three input types to read —  Email, Password and Verification Code.
> When the cursor focuses on the input, the screen reader will read the value in it.
> Add the "aria-labelledby" label to the "Email" and "Password" inputs to first read the input name,
> so that user can make clear what the input value represent.
> But the "Verification Code" input doesn't add an "aria-labelledby" label
> So user will just heard the input's default value "abcd", it will confuse the user.
>
> **fault replicate steps**:
>
> setup system:
>
> - Use docker-compose to setup the Train-Ticket System.
> - Install and start a screen reader software
>
> fault reproduce manually step:
>
> 1. Click [Flow one - Ticket Reserve]
> 2. Click [Tab] and focus the Email input, the screen reader will read the label and default value of this row
> 3. Continue click [Tab] until cursor focuses on the Verification Code row,
     > since it misses a "aria-labelledby" label, the screen reader will not read the "Verification Code" string.
>

#### Notes
Email and password input fields have an `aria-labelelledby` attribute while the input for the verification code lacks one.
Behaviour with screen reader not tested.


### ts-error-F22

#### Original fault description from readme
> ### Symptom：
> When the user switch to Flow Three - Consign & Voucher
> and click the button of "Print Voucher" if any,
> the result page displays "Empty. No data!".
>
> ### Root Cause
> The constructed SQL statement includes a wrong column name
> in the “select” part according to its “from” part

#### Original fault description from "Document" directory
(Struck through wrong information)

> Industrial fault description:
>
> The error of SQL column missing is returned upon some data request.
> The constructed SQL statement includes a wrong column name in the "select" part according to its "from" part
>
>
> TrainTicket replicated fault description:
>
> The constructed SQL statement includes a wrong column name in the "select" part according to its "from" part.
> When the user switch to Flow Three - Consign & Voucher and click the button of "Print Voucher" if any, the result page displays "Empty. No data!".
>
> ~~Failure Triggering Usage Steps:~~
>
> ~~1. Log in.~~
> ~~2. Click [Flow Two - Ticket Cancel & Ticket Change].~~
> ~~3. Click [Refresh Orders].~~
> ~~4. Select the order mentioned above and click [Cancel Order].~~
> ~~5. Click [Confirm Cancel].~~
> ~~6. You will get result of cancel. If you get SUCCESS, it means the fault does not occur.~~
>    ~~If you get WRONG, it means the fault occurs, and you will see the exception logs on the server console.~~
>
>
> ~~Failure Triggering Test Case:~~
>
> ~~There is only one test case in ts-ui-test, named [TestFlowTwoCancel.java].~~
> ~~Just run it and it will do as failure triggering usage steps mentioned above.~~

#### Notes
**Clarification**: In the context of this system the term *voucher* has the meaning *receipt* or *invoice* and **not** *coupon* or *gift card*.

The original description, in conjunction with a specific interpretation of the term *voucher*, can lead to inability to
reproduce the failure. In the previous branches the descriptions contained in the "Document" directory were mostly correct.
But this time the steps to trigger the failure are wrong. The contents of the original readme on the other hand are incomplete,
because they lack information on the necessary preconditions which have to be fulfilled in order for the "Print Voucher"
button to appear. The correct steps are:

1. Log in.
2. Complete **all** steps in **Flow One - Ticket Reserve**. (Note: tripIds starting with **T** or **Z** are not able to finish all steps). Example journey: Shang Hai -> Su Zhou
3. Click [Flow Two - Ticket Cancel & Ticket Change].
4. Click [Refresh Orders].
5. Click **Print voucher** on the previously bought and used ticket.
6. The table on the next page should display 'Empty. No data!' instead of the actual ticket data.
7. (To get to the previous page, you have to use the 'Back' button of your browser.)


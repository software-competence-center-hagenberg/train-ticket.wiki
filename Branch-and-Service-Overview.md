## Branch overview

| Branch           | Version Group         | Number of services (backend + frontend) | Deviation Note                                                                               | Could be triggered with EvoMaster                      |
|------------------|-----------------------|-----------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------|
| master           | master_grp            | 45                                      | Free from deliberately injected faults. Newer system version, differences in endpoints.      |                                                        |
| ts-error-cleaned | error_grp             | 41                                      | Free from deliberately injected faults. Same system version as other error branches.         |                                                        |
| ts-error-F1      | error_grp             | 41                                      | Random Timeout / Delay / Sleep in one service. Described as network delay                    | Yes                                                    |
| ts-error-F3      | error_grp             | 41                                      | JVM Memory exceeded, aborts query                                                            | Once. Limited by current test setup                    |
| ts-error-F4      | error_grp             | 41                                      | Longer response times due to HTTPs between microservices, no obvious error                   | Yes                                                    |
| ts-error-F6      | error_grp voucher_grp | 42                                      | Timeout                                                                                      | Yes                                                    |
| ts-error-F8      | error_grp             | 41                                      | Logic error. Canceling with VIP user always fails                                            | Yes                                                    |
| ts-error-F9      | error_grp voucher_grp | 42                                      | CSS styling error.                                                                           | No. Hosted by nginx                                    |
| ts-error-F10     | error_grp             | 41                                      | Logic error. Application allows duplicate document ids                                       | Yes                                                    |
| ts-error-F11     | error_grp             | 41                                      | Race condition  / Timeout ?                                                                  | Yes                                                    |
| ts-error-F12     | error_grp             | 41                                      | Programming error. It is impossible to cancel an order when one of the stations is locked.   | No. Needs interaction between two separate services    |
| ts-error-F14     | error_grp             | 41                                      | Programming error. Wrong price calculation or wrong system configuration (depends on POV)    | Yes                                                    |
| ts-error-F15     | error_grp voucher_grp | 42                                      | Configuration error. Request body size for "Confirm Ticket" is too small for some requests.  | Yes                                                    |
| ts-error-F16     | error_grp             | 41                                      | Configuration error. Request body size in "ts-admin-route-service"                           | Yes                                                    |
| ts-error-F17     | error_grp voucher_grp | 42                                      | Timeout while waiting for ts-voucher-service. Sleep in SQL used to "simulate" nested SELECTS | No. Needs direct call to ts-voucher-service (not Java) |
| ts-error-F18     | error_grp voucher_grp | 42                                      | Unexpected response from backend to frontend. A JSON property is null.                       | Yes                                                    |
| ts-error-F19     | error_grp voucher_grp | 42                                      | Different / "wrong" response from backend to frontend. A detail in currency formatting.      | Yes, but it is not dectable                            |
| ts-error-F20     | error_grp voucher_grp | 42                                      | Usage of different versions of DTOs between services                                         | Yes                                                    |
| ts-error-F21     | error_grp voucher_grp | 42                                      | Missing HTML attribute for screen reader                                                     | Yes                                                    |
| ts-error-F22     | error_grp voucher_grp | 42                                      | Programming error in ts-voucher-service (error in SQL). No data delivered to frontend.       | No. ts-voucher-service is written in Python.           |
| ts-error-F2      | error_grp_2           | 41                                      | Race condition leading to error msg                                                          | Yes                                                    |
| ts-error-F5      | error_grp_2           | 41                                      | Threadpool limit exceeded then returns null                                                  | Yes                                                    |
| ts-error-F7      | error_grp_3           | 41                                      | Random delay of a "third party" service leads to timeout                                     | Yes                                                    |
| ts-error-F13     | error_grp_4           | 41                                      | Race condition. Canceling a booked ticket while its payment is processed is possible.        | Yes, with the help of ts-launcher                      |


**All**: [master_grp, error_grp, error_grp2, error_grp3, error_grp4]

**All error groups**: [error_grp, error_grp2, error_grp3, error_grp4]

**Voucher group**: [ts-error-F6, ts-error-F9, ts-error-F15, ts-error-F17, ts-error-F18, ts-error-F19, ts-error-F20, ts-error-F21, ts-error-F22]
The ts-voucher-service is written in Python and has a MySQL database as opposed to the MongoDBs of the remaining
services. An additional reset procedure during the execution of EvoMaster is not needed, because this service has no
incoming connections besides the user front end.

**Instrumentation**: We instrument all Java services with an OTEL agent which sends traces and other information to
collectors.
With the OTEL collector we open up metric endpoints for each of the Java services. We scrape them with a Prometheus
deployment.

The column `Outside Port` lists the port, which is exposed outside the Kubernetes / Minikube cluster. This direct access
is not necessary for the proper functioning of the system, but it makes executing certain experiments easier. When 
accessing the system through the front end provided by `ts-ui-dashboard` the requests are routed either through 
`ts-ui-dashboard` for all error branches (nginx set up as a reverse proxy) or `ts-gateway-service` for the master branch.

## Backend services

| Service                      | Outside Port | Language   | Swagger | Available In     |
|------------------------------|--------------|------------|---------|------------------|
| ts-admin-basic-info-service  | 30030        | Java       | ✅       | All              |
| ts-admin-order-service       | 30031        | Java       | ✅       | All              |
| ts-admin-route-service       | 30032        | Java       | ✅       | All              |
| ts-admin-travel-service      | 30033        | Java       | ✅       | All              |
| ts-admin-user-service        | 30034        | Java       | ✅       | All              |
| ts-assurance-service         | 30035        | Java       | ✅       | All              |
| ts-basic-service             | 30038        | Java       | ✅       | All              |
| ts-cancel-service            | 30039        | Java       | ✅       | All              |
| ts-config-service            | 30040        | Java       | ✅       | All              |
| ts-consign-price-service     | 30041        | Java       | ✅       | All              |
| ts-consign-service           | 30042        | Java       | ✅       | All              |
| ts-contacts-service          | 30043        | Java       | ✅       | All              |
| ts-execute-service           | 30045        | Java       | ✅       | All              |
| ts-food-service              | 30046        | Java       | ✅       | All              |
| ts-inside-payment-service    | 30047        | Java       | ✅       | All              |
| ts-notification-service      | 30049        | Java       | ✅       | All              |
| ts-order-other-service       | 30050        | Java       | ✅       | All              |
| ts-order-service             | 30051        | Java       | ✅       | All              |
| ts-payment-service           | 30052        | Java       | ✅       | All              |
| ts-preserve-other-service    | 30053        | Java       | ✅       | All              |
| ts-preserve-service          | 30054        | Java       | ✅       | All              |
| ts-price-service             | 30055        | Java       | ✅       | All              |
| ts-rebook-service            | 30056        | Java       | ✅       | All              |
| ts-route-plan-service        | 30057        | Java       | ✅       | All              |
| ts-route-service             | 30058        | Java       | ✅       | All              |
| ts-seat-service              | 30059        | Java       | ✅       | All              |
| ts-security-service          | 30060        | Java       | ✅       | All              |
| ts-station-service           | 30062        | Java       | ✅       | All              |
| ts-train-service             | 30065        | Java       | ✅       | All              |
| ts-travel-plan-service       | 30066        | Java       | ✅       | All              |
| ts-travel-service            | 30067        | Java       | ✅       | All              |
| ts-travel2-service           | 30068        | Java       | ✅       | All              |
| ts-verification-code-service | 30070        | Java       | ✅       | All              |
| ts-food-map-service          | 30073        | Java       | ✅       | All error groups |
| ts-ticketinfo-service        | 30074        | Java       | ✅       | All error groups |
| ts-login-service             | 30075        | Java       | ✅       | All error groups |
| ts-sso-service               | 30076        | Java       | ✅       | All error groups |
| ts-register-service          | 30077        | Java       | ✅       | All error groups |
| ts-auth-service              | 30036        | Java       | ✅       | master_grp       |
| ts-station-food-service      | 30061        | Java       | ✅       | master_grp       |
| ts-train-food-service        | 30064        | Java       | ✅       | master_grp       |
| ts-user-service              | 30069        | Java       | ✅       | master_grp       |
| ts-food-delivery-service     | 30081        | Java       | ✅       | master_grp       |
| ts-wait-order-service        | 30082        | Java       | ✅       | master_grp       |
| ts-delivery-service          | 30044        | Java       | ❌       | master_grp       |
| ts-gateway-service           | 30467        | Java       | ❌       | master_grp       |
| ts-avatar-service            | 30037        | Python     | ❌       | master_grp       |
| ts-ticket-office-service     | 30063        | JavaScript | ❌       | All              |
| ts-news-service              | 30048        | GO         | ❌       | All              |
| ts-voucher-service           | 30071        | Python     | ❌       | Voucher group    |

## 1 Frontend

| Service         | Outside Port | Language          | Swagger | Available In |
|-----------------|--------------|-------------------|---------|--------------|
| ts-ui-dashboard | 32677        | JavaScript + HTML | ❌       | All          |

## 2 Helper services for triggering errors

| Service                | Outside Port | Language | Swagger | Available In |
|------------------------|--------------|----------|---------|--------------|
| ts-click-twice-service | 30078        | Java     | ✅       | error_grp_2  |
| ts-launcher            | 30080        | Java     | ❌       | error_grp_4  |

## 1 'External' service

| Service                  | Outside Port | Language   | Swagger | Available In |
|--------------------------|--------------|------------|---------|--------------|
| ts-rest-external-service | 30079        | JavaScript | ❌       | error_grp_3  |


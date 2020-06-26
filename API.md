# API v.0.0.0

## 1. Session establishment

## 2. Session communication 

### 2.1 Message broadcasting

|  Request type | uri                                  |
|---------------|--------------------------------------|
|   POST        |   /v0/session/:id/user/:id/broadcast |

|  Response code | response body | description                          |
|----------------|---------------|--------------------------------------|
| 200            |  empty        | The message has been properly queued |


### 2.2 Message polling

|  Request type  |  uri                           |
|----------------|--------------------------------|
|   GET          | /v0/session/:id/user/:id/queue |

|  Response code | response body       | description                                                      |
|----------------|---------------------|------------------------------------------------------------------|
| 200            |  message from queue | The oldest message in queue has been popped and sent in response |
| 204            |  empty              | No message in user's queue                                       |

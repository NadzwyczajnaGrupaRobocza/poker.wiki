# API v.0.0.0

## 1. Session establishment
| Request type | uri               |
|--------------|-------------------|
| PUT          |  /session/create/ |

Session create request is a json file containing containing creator's user id and user ids of other participants. Response from the server contains a json file with the new sessions id.

## 2. Session communication 

### 2.1 Message broadcasting

|  Request type | uri                                            |
|---------------|------------------------------------------------|
|   POST        |   /session/:session_id/user/:user_id/broadcast |

|  Response code | response body | description                          |
|----------------|---------------|--------------------------------------|
| 200            |  empty        | The message has been properly queued |


### 2.2 Message polling

|  Request type  |  uri                           |
|----------------|--------------------------------|
|   GET          | /user/:user_id/queue           |

|  Response code | response body        | description                                                      |
|----------------|----------------------|------------------------------------------------------------------|
| 200            |  messages from queue | All messages in queue has been popped and sent in response       |
| 204            |  empty               | No message in user's queue                                       |
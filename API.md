# API v.0.0.0

## 1. Session establishment
| Request type | uri |
|--------------|------|
| PUT          |  /session/create/ |

Session create request is a json file containing containing creator's user id and user ids of other participants. Response from the server contains a json file with the new sessions id.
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
| 200            |  message from queue | ~~The oldest message~~ **All messages** (efficiency?) in queue has been popped and sent in response |
| 204            |  empty              | No message in user's queue                                       |

Remark (LM): I thing the polling mechanism should not be tied to a session. Primarily because it'd require creating a separate polling queue for checking for requests to join session. One msg queue per user seems to be a simpler desing than multiple message queues for each user.

Remark (LM): I'm not sure if we need version in the uri. Although maybe some sort of 'namespaceing', i.e. prefixing everything with something like '/poker' might be useful.

Remark (LM): I don't think we need to care about HTTP response codes that much - perks of using high level library. :-)
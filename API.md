# API v.0.0.0

## 1. Session establishment
| Request type | uri               |
|--------------|-------------------|
| PUT          |  /session/create/ |

Session create request is a json file containing containing creator's user id and user ids of other participants. Response from the server contains a json file with the new sessions id.

Remark (LZ): Do we really need to hides ids inside message? What do you think about exposing it in the uri, eg. /session/create#ids=<user_id>,<other_user1><other_user2>?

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

Remark (LM): I thing the polling mechanism should not be tied to a session. Primarily because it'd require creating a separate polling queue for checking for requests to join session. One msg queue per user seems to be a simpler design than multiple message queues for each user.
(LZ): I acknowledged

Remark (LM): I'm not sure if we need version in the uri. Although maybe some sort of 'namespaceing', i.e. prefixing everything with something like '/poker' might be useful.
(LZ): The version in uri can help to add a new interface without breaking the old one, however in this stage of project I must admit that it doesn't brings benefits. Nevertheless I would like to not add any other namespaces, especially 'poker'. The logic of this server is universal for many projects not only for a poker game purpose.

Remark (LM): I don't think we need to care about HTTP response codes that much - perks of using high level library. :-)
(LZ): But they may be helpful to show what kind operations we will support
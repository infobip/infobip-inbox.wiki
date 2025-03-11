
## Authorization

To be able to work with the Inbox solution, you need to provide an authorization token. This token is used to access
the Inbox API and should be generated and injected by the backend as part of a more secure authentication flow called
**OAuth Pushed Authorization Requests (PAR)**.

### Prerequisites

1. You should have [Infobip account](https://www.infobip.com/docs/essentials/getting-started/create-an-account) with **Account Management** role.
2. You need to generate API key ([here](https://portal.infobip.com/dev/api-keys)) with the following **API scopes**:
  - **account-management:manage** - to be able to initiate OAuth PAR flow
  - **conversations:manage** - to be able to manage conversations
  - and channel based scopes (depending on which messaging channel is used):
    - **live-chat:manage** (if using Live Chat)
    - **messenger:manage** (if using Messenger)
    - **rcs:manage** (if using RCS)
    - **sms:manage** (if using SMS)
    - **whatsapp:manage** (if using WhatsApp)

### How to generate an authorization token

This part should be done on your backend before rendering frontend with the Inbox component.

1. Initiate **OAuth PAR flow** by sending a `POST` request to the following URL:
   ```
   POST https://api.infobip.com/embeddable/1/auth/par
   ```
   with the following headers:
   ```
   'Content-Type': 'application/json'
   'Authorization': 'App <api-key>'
   ```
   with the following payload:
   ```json
   {
     "scopes": [
       "conversations:manage",
       "live-chat:manage",
       "messenger:manage",
       "rcs:manage",
       "sms:manage", 
       "whatsapp:manage"
     ]
   }
   ```

   `cURL` request would look like this:
   ```bash
   curl --location 'https://api.infobip.com/embeddable/1/auth/par' \
     --header 'Authorization: App <api-key>' \
     --header 'Content-Type: application/json' \
     --data '{
       "scopes": [
         "conversations:manage",
         "live-chat:manage",
         "messenger:manage",
         "rcs:manage",
         "sms:manage",
         "whatsapp:manage"
       ]
     }'
   ```
2. The response will contain the object with `request_uri` parameter.
3. This `request_uri` parameter should be passed to the Inbox component as the `authToken` attribute.
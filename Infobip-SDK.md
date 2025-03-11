## Inbox SDK

### SDK documentation

Documentation for the Inbox SDK, detailing all methods along with their input and output parameters, is provided with
each SDK version and is available at the following link: https://cdn-embeddings.infobip.com/inbox/sdk/v0/docs/classes/index.Client.html

### How to use

Releases of Inbox SDK are hosted on a CDN and can be included directly in your web application using a `<script>` tag.

```html
<script src="https://cdn-embeddings.infobip.com/inbox/sdk/v0/infobip-inbox-sdk.js"></script>
<!-- or minified version without comments -->
<script src="https://cdn-embeddings.infobip.com/inbox/sdk/v0/infobip-inbox-sdk.min.js"></script>
```

When included this way, `infobip-inbox-sdk.js` defines a browser global `InfobipInboxSdk` which you can use as follows:

```javascript
// promise-based approach
window.InfobipInboxSdk.Client.init({ authToken: '<auth-token>' })
    .then(client => {
        return client.getConversations();
    })
    .then(conversations => {
        console.log('Conversations:', conversations);
    })
    .catch(error => {
        console.error('Error:', error);
    });

// async/await approach
const client = await window.InfobipInboxSdk.Client.init({ authToken: '<auth-token>' });
const conversations = await client.getConversations();
console.log('Conversations:', conversations);
```

### Note

The `authToken` parameter in the `init` method should be a token that is resolved on backend with OAuth PAR auth flow.

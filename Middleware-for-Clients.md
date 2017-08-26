To make authorized requests to your data API you need to include the auth token in each request. When using a client for data access, your client needs a way to get your auth token. React Devise provides middleware to add authentication to all requests. 

Here's an example of how to use React Devise middleware with with [Apollo](https://github.com/apollographql/apollo):

```js
import ApolloClient, {createNetworkInterface} from 'apollo-client';
import {addAuthorizationHeaderToRequest} from 'react-devise';

const networkInterface = createNetworkInterface({
  uri: '/graphql'
});

networkInterface.use([{
  applyMiddleware: addAuthorizationHeaderToRequest
}]);
```

`addAuthorizationHeaderToRequest` takes a `request` and an optional `next` callback.
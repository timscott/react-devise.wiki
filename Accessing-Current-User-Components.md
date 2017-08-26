To access `currentUser` in your components, just access it from the store as any other state.
```js
import React from 'react';
import {connect} from 'react-redux';

const Home = ({currentUser, auth: {AuthLinks}}) => {
  return (
    <div>
      <h1>Welcome {currentUser.email}</h1>
    </div>
  );
};

export default connect( state => {
  return {
    currentUser: state.currentUser
  };
})(Home);
```
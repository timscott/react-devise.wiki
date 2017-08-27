To access `currentUser` in your components, just access it from the store as any other state.
```js
import React from 'react';
import {connect} from 'react-redux';

const Home = ({currentUser}) => {
  return (
    <div>
      <h1>Welcome {currentUser.email}</h1>
    </div>
  );
};

const mapStateToProps = state => {
  return {
    currentUser: state.currentUser
  };
};

export default connect(mapStateToProps)(Home);
```

[NEXT: Accessing Configuration in Your Components >](Accessing-Configuration-in-Your-Components)
# Usage

1. Call `initReactDevise` as early as possible in your application, and before using any other part of React Devise. This function returns a function which returns the config object.

2. Add `reactDeviseReducers` to your store.

3. Within the `Router` element call `authRoutes`. `authRoutes` takes two arguments:

| Arg         | Default                      | Description                                                                                                                      |
|-------------|------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| `wrapper`   | `Route`                      | Useful when you have a higher order component that wraps routes with a layout, for example.                                      |
| `notFound`  | `() => <div>Not Found</div>` | The component to render when the route matches the top level route (e.g., `/users`) but does not match any nested route. |

```js
import {createStore, combineReducers} from 'redux';
import {Provider} from 'react-redux';
import {Router, Route, Switch} from 'react-router-dom';
import createBrowserHistory from 'history/createBrowserHistory';
import reducers from './reducers'
import {initReactDevise, authRoutes, PrivateRoute} from 'react-devise';
import reactDeviseReducers from 'react-devise/lib/reducers';

const {clientResourceName} = initReactDevise()();

const store = createStore(
  combineReducers({
    ...reducers,
    ...reactDeviseReducers
  })
);

const App = () => {
  return (
    <Provider store={store}/>
      <Router history={createBrowserHistory()}>
        <Switch>
          <PrivateRoute exact path="/products" component={Products} />
          <Route exact path="/" component={Home} />
          {authRoutes({notFoundComponent: NotFound})}
          <Route component={NotFound} />
        </Switch>
      </Router>
    </Provider>
  );
}
```

## PrivateRoute

Use `PrivateRoute` for any route that requires authorization. If the user visits a private route while not authorized, he will be redirected to the login route.

By default `PrivateRoute` uses `currentUser.isLoggedIn` to decide if the user is authorized. You can override this with the `authorize` prop, a function that returns an object in the form `{authorized, redirectTo}`.

```js
<PrivateRoute exact
  path="/admin"
  component={Admin}
  authorize={currentUser => {{
    authorized: currentUser.isAdmin,
    redirectTo: {
      pathname: '/unauthorized'
    }
  }}
/>
```

`redirectTo` is a react-router [location](https://reacttraining.com/react-router/web/api/Redirect) which defaults to the login route. However, keep in mind that the login component redirects to the referrer when `currentUser.isLoggedIn` equals `true`. This can ___cause a redirect loop___. So normally you should provide a custom unauthorized route.

> **ATTENTION**: _`PrivateRoute` does **not** protect your server. It only prevents routing to client components. It would be very easy for a user to circumvent. Your server must handle authorization of any calls that originate from private routes or anywhere in your client application._
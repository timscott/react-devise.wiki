React Devise provides three ways to customize views:

* configure the default view plugin
* customize built-in views with plugins
* replace some or all of them with custom views.

## Configure the Default View Plugin

```js
initReactDevise({
  // other config
  defaultViewPluginSettings: {
    formProps = {
      className: 'my-auth-form'
    },
    fieldErrorProps = {
      className: 'auth-field-error',
      style: {
        color: 'red'
      }
    },
    fieldWarningProps = {
      className: 'auth-field-warning',
      style: {
        fontWeight: 'bold'
      }
    },
  }
});
```

To see the available settings, look at the [default plugin]( https://github.com/timscott/react-devise/blob/master/src/config/viewPluginPlain.js).

## Customize Built-In Views with Plugins

The following example uses the [`react-devise-material-ui`](https://github.com/timscott/react-devise-material-ui) plugin in combination with a custom plugin.

```js
import ReactDeviseMaterialUI from 'react-devise-material-ui';
import {Form, Alert, UnstyledList, AuthListItem, FormError, AuthHeading, AuthViewContainer} from '../components';

const myCustomPlugin = {
  Form,
  FormError,
  Alert,
  AuthLinksList: UnstyledList,
  AuthLinksListItem: AuthListItem,
  Heading: AuthHeading,
  View: AuthViewContainer
};

initReactDevise({
  // other config
  viewPlugins: [
    ReactDeviseMaterialUI.plugin(),
    myCustomPlugin
  ]
});
```

View plugins are merged in order *after* the default plugin. Taking the code sample above, `myCustomPlugin` supersedes `ReactDeviseMaterialUI` plugin, which in turn supersedes the default plugin.

To understand how a plugin is constructed is, look at React Devise's [default plugin](https://github.com/timscott/react-devise/blob/master/src/config/viewPluginPlain.js).

## Custom Views

You can replace any or all built-in views with custom views. Specify custom views in the `routes` configuration. In the following example, `MyFancySignupForm` is a custom component that you have created in your app. 

```js
import {MyFancySignupForm} from '../components';

initReactDevise({
  // other config
  routes: {
    signup: {
      component: MyFancySignupForm
    }
  }
});
```

To customize views, consider copy-pasting the [built-in views](https://github.com/timscott/react-devise/tree/master/src/views) as a starting point.
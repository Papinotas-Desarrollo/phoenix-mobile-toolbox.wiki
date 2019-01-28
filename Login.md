How to use:

```
  import { Login } from 'phoenix-mobile-toolbox';

  <Login.LoginScreen />
```

Component Tree:
```
  Login
    `- LoginScreen 
    `- LoginHeader
    `- LoginBody
    `- LoginButtons
```

The component is build on 3 different secondary components: `LoginHeader`, `LoginBody`, `LoginButtons`.
The main component is `Login.LoginScreen` that includes all secondary components.

## Props: 
### LoginHeader

| Prop | type |
| --- | --- |
| source | require() |
| headerStyle | StyleSheet |

### LoginBody

| Prop | type |
| --- | --- |
| bodyTitle | String |
| bodySubtitle | String |
| beforeInputText | String |
| firstInputPlaceholder | String |
| secondInputPlaceholder | String |
| onChangeEmail | Function `Required`|
| onChangePassword | Function `Required`|

### LoginButtons

| Prop | type |
| --- | --- |
| buttons | Array of React.Node `Buttons recommended`|

### LoginScreen

Contains all props
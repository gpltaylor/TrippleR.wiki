This guide will show you how to install and use TrippleR to manage navigation and state within your Redux/React-Router application. For this to work, you must use the latest version of the React-Router V4.

A full working demo can be found in the "examples" folder of the main project.

## Youtube Tutorial
[Youtube - Setting up TrippleR](https://www.youtube.com/watch?v=1AfqamagX88&index=1&list=PL8vZpHuqa_hMvnPxFoY2RzYYU88DJELLN)

## Create React App
We are going to use the React bootstrap/seed scripts to create a new application as this is the simplest way to get started.

```
npm install create-react-app
create-react-app example
cd example
npm install redux --save
npm install react-redux --save
npm install react-router@next --save
npm install trippler --save
```

By now you should have a simple React Application setup with Redux and TrippleR installed.

## Redux Setup
TrippleR required three core parts of Redux
* Combined Reducers
* Middleware
* Connect

We use a custom combined Reducer called "rrr" that holds state data required for navigation. We also use middleware to asynchronously update state. This allows the state to be reset to "happy defaults" and allow the navigation to work.

## Store
We create a store that includes the reducer and middleware for TrippleR. 

```
// store.js
import { createStore, applyMiddleware, combineReducers} from "redux";
import { rrrMiddleware } from "trippler";
import reducers from "./reducers";
const store = createStore(
    combineReducers(reducers), 
    applyMiddleware(rrrMiddleware));
```

## Reducers
The reducers must include the rrrReducer and it must be called "rrr" otherwise the code will not work.
```
// reducers/index.js 
import { rrrReducer } from "trippler";
export default {
    otherReduders,
    rrr: rrrReducer // It's vital this is called "rrr" 
}
```

## Dispatch
You setup calls to dispatch, like any normal Redux/Connect application. If you can get access to "dispatch", then you can use TrippleR.

```
// navigation.js
import { navigateTo } from "trippler";
const mapToProps = (dispatch, ownProps) => ({
    navTo: (location) => {
        dispatch(navigateTo(location));
    }
});
```

It's that simple to setup and use TrippleR.
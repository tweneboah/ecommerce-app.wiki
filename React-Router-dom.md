* Wrap your app with BrowseRouter

* Route is the path that renders a component as a path/page

* When Route takes in a component the Route API injects some props to the component it's rendering

* We wrap Swtich with Route and what this doe is it makes sure it renders a component that matches a path and leave the rest


*params: are the url parameters. Any value that comes after /: becomes a parameter

### When a Route takes in a component to render as a route it injects three objects
1. history
2. match
3. location

# history
* This has a built in function that allows us to use browsers's back and forward 

# match is an object that contains params, url and the path the user is visiting. to access any params use ```match.params```
```{props.match.params.hatId}```

# history

* We have to ways of navigating in react
1. Link 
2. push from history

## NOTE: 
Any component that is rendered by Route does not have history, match and location and this makes a component to use Link and history. For example when creating a header
```js
import React from 'react';
import './App.css';
import HomePage from './Pages/HomePage/Home';
import {Route, Link } from 'react-router-dom'


const Hats = (props) => {

  console.log('Hats', props)
  return (
    <div>
      <h1>Hats Route</h1>
      {props.match.params[0]}
    </div>
  )
}

const HatsDetail = (props) => {
  console.log('hats Detail', props)
  return (
    <div>
      
      <h1>Details</h1>
      <h1>The hat's id is :  {props.match.params.hatId}</h1>
    </div>
  )
}


function App(props) {
  console.log('App', props)
  return (
    <div className="App">
     <Link to = '/hats'>Hats</Link>
       <Route exact path = '/hats' component = {Hats}/>
       <Route exact path = '/hats/:hatId' component = {HatsDetail}/>
       <Route exact path = '/' component = {HomePage}/>
    </div>
  );
}

export default App;

```

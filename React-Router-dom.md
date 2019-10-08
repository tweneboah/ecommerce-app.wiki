* Wrap your app with BrowseRouter

* Route is the path that renders a component as a path/page

* When Route takes in a component the Route API injects some props to the component it's rendering

* We wrap Swtich with Route and what this doe is it makes sure it renders a component that matches a path and leave the rest


*params: are the url parameters. Any value that comes after /: becomes a parameter

### When a Route takes in a component to render as a route it injects three objects
1. history
2. match
3. location
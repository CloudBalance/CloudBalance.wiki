So check it.  Here are the basics, where you should being if you were to take up this project whether you have a background in React/Flux or not.

# React/Flux Tutorial

React is a view renderer. That is all.
Flux is a methodology/architecture for manipulating and storing the information that you're rendering. Basically, Flux is one way to build the "MC" of your MVC (with React being your "V"). Here are some other materials to bring you up to speed on React and Flux:

* [Egghead - React Tutorial Videos & Examples](https://egghead.io/lessons/react-development-environment-setup)
These videos are great primers, but keep in mind there are a few minor practices that they use that are being deprecated. For example, they use the method ```renderComponent``` instead of ```render```, which causes a warning, but still works. For the most up-to-date practices (but, frankly, not as good of a walkthrough), look to the other sources below.
* [Facebook Example Code for Simple Apps](https://github.com/facebook/flux/tree/master/examples)
Learn by going to the source. Use their code as a model. The architecture is based straight off of these example projects.
* [React Docs](http://facebook.github.io/react/)
Again, the source. Good as gold with these prior examples.
* [Flux Docs](https://facebook.github.io/flux/)

## React concepts and actions

### JSX

{/* This is how you comment in JSX */}


### ```React.createClass({})```

This method creates a React component for you. When you 

### ```render```

This method is the mo

### ```getInitialState```

### ```componentDidMount```

### ```componentWillUnmount```


## Gulp

We used gulp for the build process. While it's not a perfect process set up right now, we've documented it well (see the [Build Process Wiki](https://github.com/CloudBalance/CloudBalance/wiki/Build-Process)). And it's been instrumental in development and testing.

To understand the Gulpfile, check out this quick video, which I used to create ours: (https://egghead.io/lessons/react-development-environment-setup)


React does not have a UI router built in, and we didn't implement one for our MVP (minimum viable product). I've recently heard of react-router, which is supposed to be sweet. I also hear that the Backbone router works fine. As it stands, we created separate pages for login, and the server does all of the routing.

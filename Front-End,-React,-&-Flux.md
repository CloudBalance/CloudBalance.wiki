So check it.  Here are the basics, where you should being if you were to take up this project whether you have a background in React/Flux or not.

# Front End Architecture

If you haven't done anything with React before, skip this section for now. Come back after going through some of the tutorial materials below. Here are a few basic explanations about the front end of our app that should be helpful.

This is our structure of React components

.

+-- App

|   +-- Header

|   +-- MainSection

    |   +-- Search

    |   +-- Dropbox

    |   +-- Google

|   +-- Footer



State (```this.state```) for the React components is held entirely within the MainSection components. The ajax call to retrieve the data is in MainSection, which then updates the state just in MainSection.  Then, the MainSection passes the data along as a property (```this.props```) to the Dropbox and Google components. In turn, these components pass along their property data, item by item, in an array of list items with File components within them.



# React/Flux Tutorial

React is a view renderer. That is all.
Flux is a methodology/architecture for manipulating and storing the information that you're rendering. Basically, Flux is one way to build the "MC" of your MVC (with React being your "V"). Here are some other materials to bring you up to speed on React and Flux:

* [Egghead - React Tutorial Videos & Examples](https://egghead.io/lessons/react-development-environment-setup)

These videos are great primers, but keep in mind there are a few minor practices that they use that are being deprecated. For example, they use the method ```renderComponent``` instead of ```render```, which causes a warning, but still works. For the most up-to-date practices (but, frankly, not as good of a walkthrough), look to the other sources below.
* [Facebook Example Code for Simple Apps](https://github.com/facebook/flux/tree/master/examples)

Learn by going to the source. Use their code as a model. The architecture is based straight off of these example projects.
* [React Docs](http://facebook.github.io/react/) and [Flux Docs](https://facebook.github.io/flux/)

Again, the source. Good as gold with these prior examples.



## React concepts and actions

### JSX

It's a cross between Javascript and XML. It ALMOST looks like HTML.
{/* This is how you comment in JSX */}
In JSX, "class" is ```className```.


### ```React.createClass({})```

This method creates a React component for you. When you 

### ```render```

This method is the one essential method within a React component. It can return either Javascript or JSX. We have it set to return JSX in our app because that's just the easiest way to do it. That's why they put it in.
It can return one DOM object (assuming you're using JSX, like us), but you can nest other DOM objects inside it. If you try to return two sibling objects without a container, you will get an error.

Unless you put an open parens on the first line of the return statement, you have to place the returned object onto the same line. So every return call is followed by an open parens.
 
Invoked whenever this.props changes for the component (and maybe some other times). Otherwise, you may have to re-render manually, which we do in the MainSection component when the intial Ajax request for data returns.

### ```getInitialState```

### ```componentDidMount```

### ```componentWillUnmount```

### ```setState```

## Gulp

We used gulp for the build process. While it's not a perfect process set up right now, we've documented it well (see the [Build Process Wiki](https://github.com/CloudBalance/CloudBalance/wiki/Build-Process)). And it's been instrumental in development and testing.

To understand the Gulpfile, check out this quick video, which I used to create ours: (https://egghead.io/lessons/react-development-environment-setup)


React does not have a UI router built in, and we didn't implement one for our MVP (minimum viable product). I've recently heard of react-router, which is supposed to be sweet. I also hear that the Backbone router works fine. As it stands, we created separate pages for login, and the server does all of the routing.
# The Virtual DOM

* As stated previously, React creates a Virtual DOM in memory. We will look at how the Virtual Dom changes, and how that works without querying the server. React intercepts what would go to the server and change the DOM and changes it in the Virtual DOM instead.

# React Basics

* The app that you are starting with has very little in it at the moment, and we aim to keep it as streamlined as possible.

![image](https://user-images.githubusercontent.com/77250752/199837276-7ff4aa81-4358-4562-9be0-b52acd6cdab2.png)

* Almost everything that we create will be done with React and passed into the root div.
* This is because React uses `ReactDOM.render` to pass everything through the div itself.

![image](https://user-images.githubusercontent.com/77250752/199837566-daa9cb67-c5fd-4c2c-8c5d-927436459825.png)

* Comment out this line in your index.js

![image](https://user-images.githubusercontent.com/77250752/199847638-2e134062-0683-4f87-a26e-732d9507224b.png)

# JSX

* JSX stands for JavaScript XML, and it lets us write HTML in React. We can simplify the process of writing HTML within React using JSX, it does this by converting HTML tags into React elements.

* Copy and paste the below code into index.js


```
//This shows how we can pass a larger value by assigning a variable to it using JSX.
const element = <h1>This is a basic example for 255</h1>
ReactDOM.render(element, document.getElementById("root"))
```


* As you saved the file it changed the app to look like this,

![image](https://user-images.githubusercontent.com/77250752/199847920-d72fb172-9158-4cf5-8a2f-fa70256f5d0d.png)

* This happened because JSX allows us to write HTML directly within the JavaScript code.
* Comment out the lines you just added to index.js. Copy and paste the code shown below.


```
//This shows how an entire webpage can be created inside and passed through one variable. We do this by creating empty opening and closing tags.
const element2 = <>
<h1>This is a basic example within a single variable</h1>
<p>What does it look like to have everything in one variable?</p>
<p>It looks like this.</p>
</>
ReactDOM.render(element2, document.getElementById("root"))
```


* The above code allows us to write in HTML within empty opening and closing tags. It is then rendered through the root div on the index.html page.

![image](https://user-images.githubusercontent.com/77250752/199849490-81a5bd45-0dd9-4ca9-ab34-25bb2eeb704e.png)

* Feel free to experiment with creating content within the empty tags to see how it works in real time.

# Components

* Comment out the code you put in, copy and paste the below code.


```
//Fourth example
//All of this is created much easier, and with more repeatability by creating a function component.
//Within functions we can have JS.
function Webpage() {
    const name = "ENTER NAME HERE"

    return <section>
        <header>
            <h1>Function example!</h1>
            <p>Hello {name}!</p>
            <p>At last! Another example!</p>
        </header>
    </section>
}

ReactDOM.render(<Webpage />,document.getElementById("root"))
```


![image](https://user-images.githubusercontent.com/77250752/199852322-6dbdced3-f7d3-4592-a7b7-6d23816c256e.png)

* We can create function components within React, and other types of components not covered here. See https://www.w3schools.com/REACT/react_components.asp for more examples.
* For the sake of this lesson though we will just learn the basics.
* A function is created by declaring and naming it, we follow with parentheses and curly braces.

`function Webpage() {} `

* Within the function we can create variables that we can access within our code using curly braces.

![image](https://user-images.githubusercontent.com/77250752/199851554-8bc1e883-5a1e-4574-bf27-1eec6265f72a.png)


* To access the code we put inside the function it must be returned. We can build as much of a webpage as we want within this and pass it back.

![image](https://user-images.githubusercontent.com/77250752/199851696-0e012d35-cce1-4202-bca4-5cfcc015e3c0.png)

* Finally the ReactDOM.render comes into play again to push everything to the page. This is done by assigning the function to what amounts to a tag, which must be closed to work correctly.

![image](https://user-images.githubusercontent.com/77250752/199851955-91c9b615-26e0-42ea-8150-ea86818901f3.png)

![image](https://user-images.githubusercontent.com/77250752/199852446-965192d8-f4fc-442a-b955-6f79543e3f6e.png)

This is a small sample of what can be created with components in React. Now on to the bigger pieces.

# Bootstrap!

* Now we will do some styling to our app before adding Navigation.
* Open a new Terminal by clicking the plus to the far right of the open Terminal.

![image](https://user-images.githubusercontent.com/77250752/199853170-27020233-1cb1-4085-b70f-5769876a953c.png)

* enter this into the terminal `npm install react-bootstrap bootstrap`
* After this runs we can check to see if bootstrap has been installed by checking package.json.

![image](https://user-images.githubusercontent.com/77250752/199853463-f29b8f1c-8cf4-4726-9e42-d2b70b5ec5f1.png)

* Create a new file in the src folder named App.js

* Copy and paste the following code into App.js


```
import 'bootstrap/dist/css/bootstrap.min.css';

function App() {
    return (
      <div className="App">
  
      </div>
    );
  }
```

In the public/index.html above: <title>React App</title> add the following code:


```
<script src="https://cdn.jsdelivr.net/npm/react/umd/react.production.min.js" crossorigin></script>

<script src="https://cdn.jsdelivr.net/npm/react-dom/umd/react-dom.production.min.js" crossorigin></script>

<script	src="https://cdn.jsdelivr.net/npm/react-bootstrap@next/dist/react-bootstrap.min.js" crossorigin></script>

<script>var Alert = ReactBootstrap.Alert;</script>

```

We will need these scripts for Bootstrap and for the upcoming Navigation.

# Adding a Bootstrap Navbar

* In the src folder add a folder named components
* Inside the components folder add a file named NavbarComp.js
* Copy and paste the below code.


```
import React, { Component } from 'react'

export default class Navbarcomp extends Component {
    render () {
        return (
            <div>Navbarcomp</div>
        )
    }
}
```

* Within the div tag we will create the bootstrap Navbar.
* Delete the div tag in NavbarComp.js and replace it with the following code.

```
<div>
    <Navbar bg="dark" variant="dark" expand="lg">
        <Container>
              <Navbar.Brand href="#home">React-Bootstrap</Navbar.Brand>
              <Navbar.Toggle aria-controls="basic-navbar-nav" />
              <Navbar.Collapse id="basic-navbar-nav">
                  <Nav className="me-auto">
                      <Nav.Link href="#home">Home</Nav.Link>
                      <Nav.Link href="#about">About</Nav.Link>
                      <Nav.Link href="#contact">Contact</Nav.Link>
                  </Nav>
              </Navbar.Collapse>
         </Container>
      </Navbar>
</div>

```






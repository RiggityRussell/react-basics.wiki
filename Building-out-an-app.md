# The Virtual DOM

* As stated previously, React creates a Virtual DOM in memory. We will look at how the Virtual DOM changes, and how that works without querying the server. React intercepts what would go to the server and change the DOM and changes it in the Virtual DOM instead.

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

* This is a small sample of what can be created with components in React. Now on to the bigger pieces.
* Comment out or delete everything within index.js except for
`import React from 'react'`
and 
`import ReactDOM from "react-dom";` at the top
* Add the following code to index.js

```
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <App />
);
```


# Bootstrap and CSS

* Now we will do some styling to our app before adding Navigation.
* Create a file named App.css in the src folder. Add the following code to the App.css page

```
.App {
  text-align: center;
}

```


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
export default App;
```

* In the public/index.html above: <title>React App</title> add the following code:


```
<script src="https://cdn.jsdelivr.net/npm/react/umd/react.production.min.js" crossorigin></script>

<script src="https://cdn.jsdelivr.net/npm/react-dom/umd/react-dom.production.min.js" crossorigin></script>

<script	src="https://cdn.jsdelivr.net/npm/react-bootstrap@next/dist/react-bootstrap.min.js" crossorigin></script>

<script>var Alert = ReactBootstrap.Alert;</script>

```

* We will need these scripts for Bootstrap and for the upcoming Navigation.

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

* Add this import to the top of NavbarComp.js: `import {Container, Nav, Navbar} from 'react-bootstrap';`
* This will allow us to import multiple pieces of navigation from react-bootstrap.
* NavbarComp.js should look as so

![image](https://user-images.githubusercontent.com/77250752/199856395-4ae86bcf-3108-42c9-a021-dfbab2f44fba.png)

* Open src/App.js, at the top of the file add these imports: 

`import NavbarComp from './components/NavbarComp';`

`import './App.css';`

* This will allow us to import the navigation from NavbarComp.js and the css in the App.css page.
* While still in App.js add the component to the App function between the div’s: `<NavbarComp/>`
* App.js should look as so.

![image](https://user-images.githubusercontent.com/77250752/199856285-ac312e4c-baa9-43ed-af78-f2e4ea8779d8.png)

# Routing

* Open a new Terminal, and enter: `npm install react-router-dom`

![image](https://user-images.githubusercontent.com/77250752/200095782-ea12a46e-7da3-4b77-b50d-84ef9ca6dc7b.png)


* After this installs open NavbarComp.js and add this import to the top of the file: `import { BrowserRouter as Router, Routes, Route, Link } from "react-router-dom";`

* Above the div add the opening tag `<Router>` and at the bottom add the closing tag `</Router>`

![image](https://user-images.githubusercontent.com/77250752/199861692-df596a67-468c-439b-88a3-7c2f045bfdf3.png)

* Next modify the href links to use the routing by replacing the Nav.Link lines.

![image](https://user-images.githubusercontent.com/77250752/199857264-d4372cb2-ea53-4b36-9b0d-91cd4fd09263.png)

* Replace the above links with the following.

```
     <Nav.Link as={Link} to={"/"}>Home</Nav.Link>
     <Nav.Link as={Link} to={"/about"}>About</Nav.Link>
     <Nav.Link as={Link} to={"/contact"}>Contact</Nav.Link>
```

![image](https://user-images.githubusercontent.com/77250752/199857333-ca9a0c01-fa10-4efa-8cda-6e887a293240.png)

* Make sure to adjust the Navbrand as well like this: `<Navbar.Brand as={Link} to={"/"}>React-Bootstrap</Navbar.Brand>`

![image](https://user-images.githubusercontent.com/77250752/200089786-3cdf9817-23fe-42cf-abf5-b26bf793dc3e.png)


* While still in NavbarComp.js add the following code after the closing `</Navbar>` tag and before the closing `</div>` tag:


```
     <div>
         <Routes>
            <Route path="/about" element={<About/>}/>
            <Route path="/contact" element={<Contact/>}/>
            <Route path="/" element={<Home/>}/>
         </Routes>
     </div>
```
![image](https://user-images.githubusercontent.com/77250752/200437588-286dcda6-62d8-4b56-9f62-27652cbf4f6c.png)


* Click on extensions to the left of the page and type `es7+` into the search bar and install ES&+ React/Redux Extension.

![image](https://user-images.githubusercontent.com/77250752/200218777-099fc826-2700-45b4-b780-d6f09a26536f.png)

* Now to create the pages that you will link them to. Under components create a file named About.js.
* In the file type rafc and fill it out with es7+ 

![image](https://user-images.githubusercontent.com/77250752/199858557-fd24f3c4-df71-475f-83e6-1f3f1afa7896.png)


* If es7+ fails you (or in my case I failed es7+), it should look like this:

```
import React from 'react';

export const About = () => {
    return (
        <div>About</div>
    )
}
```

![image](https://user-images.githubusercontent.com/77250752/199858724-4988d2d2-ec00-4a3f-bdcf-f0c15ac7a0f3.png)

* You can add header tags around `<h1>About</h1>` here and add any normal html you’d like to this page. Repeat this and create a Contact.js file and Home.js file and utilize the rfac intelli-sense command from es7+, your folder structure should look like this now:

![image](https://user-images.githubusercontent.com/77250752/199858784-c1840156-dd8d-4943-bf5d-caf0f90aab49.png)

* Next you want to import your newly created components into the NavbarComp.js, copy these imports and paste them at the top of the file:

```
import { About } from './About';
import { Contact } from './Contact';
import { Home } from './Home';
```

* In NavbarComp.js go to the `<Routes>` tag and modify it to look like this:

![image](https://user-images.githubusercontent.com/77250752/199858950-a500a5a9-363e-42bc-ad2b-06b348926127.png)

* Open index.js and copy paste the below code. This code creates an object called root, that will use the createRoot to return the root we have in index.html. From there we use the object root, and this displays a piece of JSX into the React root’s browser DOM node.


```
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <App />
);
```

* It should look like the picture below.

![image](https://user-images.githubusercontent.com/77250752/200090839-e338adad-cfe2-4ea3-84bd-5c97e032470f.png)


* Reading from the top to bottom on the index.js page we import React from react, and the ReactDOM, so we can change just what needs to be changed in the app, and we import App from App.js. 
* When we are rendering the actual app we still pass it through the root tag from index.html.

* You can now view your app in the browser and it should look like this:

![image](https://user-images.githubusercontent.com/77250752/199861980-91242d00-a79b-440d-8365-dde682d95997.png)

* Head to page 3 for the final part of the lesson!
* https://github.com/RiggityRussell/react-basics/wiki/The-Clock
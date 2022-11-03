# The Virtual DOM

* As stated previously, React creates a Virtual DOM in memory. We will look at how the Virtual Dom changes, and how that works without querying the server. React intercepts what would go to the server and change the DOM and changes it in the Virtual DOM instead.

# Everything inside the div tag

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
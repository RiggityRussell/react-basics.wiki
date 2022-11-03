# The Virtual DOM

* As stated previously, React creates a Virtual DOM in memory. We will look at how the Virtual Dom changes, and how that works without querying the server. React intercepts what would go to the server and change the DOM and changes it in the Virtual DOM instead.

# Everything inside the div tag

* The app that you are starting with has very little in it at the moment, and we aim to keep it as streamlined as possible.

![image](https://user-images.githubusercontent.com/77250752/199837276-7ff4aa81-4358-4562-9be0-b52acd6cdab2.png)

* Almost everything that we create will be done with React and passed into the root div.
* This is because React uses `ReactDOM.render` to pass everything through the div itself.

![image](https://user-images.githubusercontent.com/77250752/199837566-daa9cb67-c5fd-4c2c-8c5d-927436459825.png)


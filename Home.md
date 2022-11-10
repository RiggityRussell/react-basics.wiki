
# Overview

This wiki will guide you through the basics of how React works, and some of its most important features.
The user will learn the following,
* How to create a React app.
* What a Virtual DOM is.
* Understand how a Virtual DOM works.
* Understand JSX and how it works with React.
* Routing and how to create pages in React.
* What a component is and how to create them.

# Getting Started

##  What You Should Already Know
Before starting with React.JS, you should have intermediate experience in:

* HTML
* CSS
* JavaScript

You should also have Visual Studio Code downloaded and ready to use.

## What is React?
React, sometimes referred to as a frontend JavaScript framework, is a JavaScript library created by Facebook.

React is a tool for building UI components.

## How does React Work?
React creates a VIRTUAL DOM in memory.

Instead of manipulating the browser's DOM directly, React creates a virtual DOM in memory, where it does all the necessary manipulating, before making the changes in the browser DOM.

React finds out what changes have been made, and changes only what needs to be changed.

## Node.js

Node.js® is an open-source, cross-platform JavaScript runtime environment.

Node is required for React.

It can be downloaded here --- https://nodejs.org/en/

Choose 19.0.0 Current and download.

![image](https://user-images.githubusercontent.com/77250752/199337591-8b9b987a-f086-46ec-a34c-934038e33937.png)

* To follow along with a video click here - https://www.youtube.com/watch?v=0i3l1-1fTYs


## Creating the first app

* Below we have laid out 2 options for how to create your app, from the repository or from scratch.

### Creating the app from repository (recommended).
* Navigate to the Code area of this Github.

![image](https://user-images.githubusercontent.com/77250752/199825222-81dc6c9d-a8d4-4a06-a0fd-426222f4b806.png)

* Click the green Code button on the right and select Download Zip.

![image](https://user-images.githubusercontent.com/77250752/199825387-5ba35882-414d-4c35-8c71-6f8208494696.png)

* From here Extract the files into whatever folder you want.
* Then using VS Code open the Folder. 
* You will have to use the Terminal to access a React App. If while creating it you do not see the terminal when opening VS Code it can be opened by going to the top of your screen, selecting Terminal, and clicking New Terminal.

![image](https://user-images.githubusercontent.com/77250752/199343030-534ff8a1-d2c3-4625-9608-7c12256ec16c.png)

* When opening this file from a Zipped download from Github you will need to install the Node.js packages. These are ignored by .gitignore when any react code is uploaded to Github. In the terminal enter `npm install`

![image](https://user-images.githubusercontent.com/77250752/199826466-a049d296-4aa5-4c45-bc77-84ea25e0dc9f.png)

* Once you have done this and all the necessary Node Modules have downloaded you will need to start the app by typing - `npm start`

* This will start the app, and you can see it running in your browser.

* You can skip the next section (Creating the app from scratch) if you followed this section. Proceed to Page 2
* https://github.com/RiggityRussell/react-basics/wiki/Building-out-an-app

### Creating the app from scratch.

* After Node.js has downloaded one simply needs to open a powershell window in the directory where they want their app to be created (hold shift and right click to open a powershell window in a folder). 

![image](https://user-images.githubusercontent.com/77250752/199342095-0b311551-cb43-4d44-96c9-153de80c11e7.png)

* The command to create a new react app is - `npx create-react-app react-basics`

![image](https://user-images.githubusercontent.com/77250752/199344552-c3669a28-d9b1-4172-8c1d-f09f8aeed8be.png)

* This line of code is the Node Package Manager creating a basic react app inside the folder you specified naming it whatever you put after app, in this case it is called react basics.

* This will download all the necessary components for a prebuilt React app. I find it easiest to open the folder this is contained in with VS Code. There are certainly other ways to run and open the app as well.

![image](https://user-images.githubusercontent.com/77250752/199342669-47e7cba2-92d7-45ce-b2a0-36da1479f845.png)

* You will have to use the Terminal to access a React App. If while creating it you do not see the terminal when opening VS Code it can be opened by going to the top of your screen, selecting Terminal, and clicking New Terminal.

![image](https://user-images.githubusercontent.com/77250752/199343030-534ff8a1-d2c3-4625-9608-7c12256ec16c.png)

*  Using the terminal start the app by typing - `npm start`

* This will start the app, and you can see it running in your browser.

* When looking at the open folder you should see what is represented in the picture below.

![image](https://user-images.githubusercontent.com/77250752/199827717-50619a6d-e8a1-4352-8f24-20f5fbea615c.png)

We will be deleting almost everything. 

![image](https://user-images.githubusercontent.com/77250752/199827897-86d643c9-b994-46b0-b860-ab5f7b122301.png)

* Everything in the public folder, everything in the src folder, and the README.md can all be deleted.

* Then create an index.html file in the public folder, and an index.js file in the src folder. Copy and paste the below code into the index.html file.


``` 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>React Basics</title>
</head>
<body>
    <!--Below is the only code we need to add to use React. Everything will be done through the root div.-->
    <div id="root"></div>
</body>
</html> 
```



*Copy and paste the below code into the index.js file.



```
import ReactDOM from "react-dom";

ReactDOM.render("Hello world", document.getElementById("root"));
```


* Save all changes and observe the new page. It should simply look like this.

![image](https://user-images.githubusercontent.com/77250752/199833610-9d67dd8e-33be-4cde-b1c1-f56b4482f6e6.png)

* Proceed to Page 2

* https://github.com/RiggityRussell/react-basics/wiki/Building-out-an-app
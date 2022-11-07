# Showcasing the Virtual DOM

In this final page we will showcase the Virtual DOM with a clock on the page you have already made.

## Adding the page.

* This is quite simple. Add a file in components called Clock.js

![image](https://user-images.githubusercontent.com/77250752/200201613-3536e99e-0fb7-4ce9-bb77-f16b1a0850a5.png)

* Add the code below to Clock.js

```
import { useState, useEffect } from 'react';
function Clock(){
    const [clockState, setClockState] = useState();
    
    useEffect(() => {
        setInterval(()=>{
        const date = new Date();
        setClockState(date.toLocaleTimeString());
        },1000);
        }, []);
        
        return <div>{clockState}</div>
  }
  export default Clock;
```


* The code above is a little more complicated, and has introduced some things we have not discussed yet. We will briefly go over these, but not linger on them.
* useState is known as a Hook, Hooks allow function components to have access to state and other React features.
* The React useState Hook allows us to track state in a function component. State generally refers to data or properties that need to be tracked in an application.
* useEffect is another Hook which allows you to perform side effects in your components. Some examples of side effects are: fetching data, directly updating the DOM, and timers.
* Within the code block we are creating a function component and creating a date variable that will update every second, or 1000 milliseconds. We then return that every second.
* We finally export Clock, allowing us to import it in the App.js file, which is what we do next.

![image](https://user-images.githubusercontent.com/77250752/200201979-984cb810-e417-4af7-ac12-3f4ae0dd2cf8.png)

* Add this import to the top of App.js

`import Clock from './components/Clock';`

* Add `<Clock/>` underneath the NavbarComp. See the above picture with issues.
* Once this is done save your changes and view the app, it should look like this now.

![image](https://user-images.githubusercontent.com/77250752/200202071-b035f37d-d0ad-4f5f-a784-da7a994f5a36.png)

* Now for the final piece of the puzzle. Inspect the Clock on the running page.

![image](https://user-images.githubusercontent.com/77250752/200202126-fb99a944-4013-46ea-b72e-67eff2ae88bd.png)

* Notice how it is constantly changing within the Virtual DOM, this shows the power of the Virtual DOM. Click between Home, Contact and About to see how the Clock is working to change completely separately from the rest of the page.

* You did it! Great Job. Below is the link to our Quiz
* (https://docs.google.com/forms/d/1pJlKwmfLp8PmyJIupgalBfwCkOCoHPhsbRUo0Q2ONOs/edit?ts=63621989)


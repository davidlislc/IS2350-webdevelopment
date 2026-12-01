# is2350-props

**1. How are React props passed to components?**

- A) As arguments via HTML attributes on component tags
- B) Through global window variables only
- C) Inside CSS stylesheets
- D) Via database queries

**2. In a React component receiving props, must the parameter object be named 'props'?**

- A) No, the parameter object is named props by convention, but you can call it anything you want (such as myobj)
- B) Yes, it must always be named props or React throws a syntax error
- C) No, it must always be named attributes
- D) Yes, unless using class components

**3. How must numbers, variables, objects, and arrays be sent as props compared to string literals?**

- A) Inside curly brackets { }, whereas string literals can be sent inside quotes
- B) Inside double parentheses (( )), whereas strings use single quotes
- C) Inside square brackets [ ], whereas numbers use quotes
- D) All prop values must be enclosed in double quotes

**4. Given const carInfo = { name: "Ford", model: "Mustang", color: "red", year: 1969 } passed as carinfo={carInfo}, how are its properties accessed in Car?**

- A) Using dot notation, such as props.carinfo.name and props.carinfo.color
- B) Using array indexes like props.carinfo[0]
- C) Using bracket strings only like props['name']
- D) By calling props.getCarInfo()

**5. Given const carInfo = ["Ford", "Mustang"] passed as carinfo={carInfo}, how are its elements accessed in Car?**

- A) Using array indexes, such as props.carinfo[0] and props.carinfo[1]
- B) Using props.carinfo.first and props.carinfo.second
- C) Using props.carinfo.length only
- D) Through a CSS selector

**6. How is prop destructuring shown in the function signature when a component only needs the color property?**

- A) function Car({color}) { return <h2>My car is {color}!</h2>; }
- B) function Car([color]) { return <h2>My car is {color}!</h2>; }
- C) function Car(props.color) { return <h2>My car is {color}!</h2>; }
- D) function Car({props: color}) { return <h2>My car is {color}!</h2>; }

**7. How can properties be destructured inside the component body when receiving props?**

- A) const {brand, model} = props;
- B) const [brand, model] = props;
- C) props.destruct('brand', 'model');
- D) let brand, model = props.all();

**8. What does the ...rest syntax do in function Car({color, brand, ...rest})?**

- A) Extracts color and brand while storing the remaining received properties in a rest object
- B) Deletes all properties except color and brand
- C) Converts props into a JSON string
- D) Prevents the component from re-rendering

**9. How do you assign a default value of "blue" to the color prop using destructuring?**

- A) function Car({color = "blue", brand})
- B) function Car({color || "blue", brand})
- C) function Car({color : "blue", brand})
- D) function Car(color = "blue")

**10. How are React event names and handlers written compared to HTML?**

- A) Event names use camelCase and handlers are passed inside curly braces, such as onClick={shoot}
- B) Event names use lowercase strings with parentheses, such as onclick="shoot()"
- C) Event names are prefixed with react-, such as react-click={shoot}
- D) Event handlers cannot be attached to button elements

**11. How do you pass a custom argument like "Goal!" to an event handler shoot when a button is clicked?**

- A) Use an arrow function in the attribute, such as onClick={() => shoot("Goal!")}
- B) Write onClick={shoot("Goal!")} directly without wrapping in a function
- C) Use onClick={shoot, "Goal!"}
- D) Pass arguments inside a <meta> tag

**12. In the React Event Object example onClick={(event) => shoot("Goal!", event)}, what does the second parameter b represent in shoot = (a, b) => { alert(b.type); }?**

- A) The React event object that triggered the function (such as the 'click' event)
- B) The boolean return value of alert()
- C) The DOM container ID
- D) The component's default props

**13. How does the logical && operator behave in {props.brand && <h1>My car is a {props.brand}!</h1>}?**

- A) The right side is rendered only if the left side evaluates to true
- B) The right side is rendered only if the left side is undefined
- C) Both sides are always concatenated as strings
- D) It triggers a page reload whenever props.brand changes

**14. What is the syntax of the ternary operator shown for conditional rendering?**

- A) condition ? true : false
- B) condition : true ? false
- C) if condition then true else false
- D) condition && true || false

**15. Which three CSS styling approaches are listed on the styling overview slide?**

- A) Inline styling, CSS stylesheets, and CSS Modules
- B) Inline styling, Sass mixins, and XML stylesheets
- C) CSS stylesheets, Shadow DOM only, and XSLT
- D) CSS Modules, HTML frames, and table borders

**16. How must hyphenated CSS properties like background-color be written inside a React inline style object?**

- A) In camelCase syntax, such as backgroundColor
- B) In kebab-case inside quotes with a semicolon, such as 'background-color;'
- C) In all uppercase letters, such as BACKGROUNDCOLOR
- D) Prefixed with css_, such as css_background_color

**17. How is an external CSS stylesheet like MyStylesheet.css included in a React application?**

- A) Using an import statement, such as import './MyStylesheet.css';
- B) Using a <link rel="stylesheet"> tag inside a .jsx return block
- C) By renaming it to MyStylesheet.js without importing
- D) By placing it in package.json

**18. Which benefits of React CSS-in-JS are listed in the presentation?**

- A) Write CSS using JavaScript, create component-scoped styles, use dynamic styles based on props, and avoid CSS class name conflicts
- B) Eliminate the need for JavaScript, compile CSS into SQL, and share global un-scoped rules only
- C) Disable hover and focus pseudo-classes
- D) Automatically generate REST API endpoints


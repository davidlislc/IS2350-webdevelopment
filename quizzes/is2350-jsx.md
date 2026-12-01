# is2350-jsx

**1. What does JSX stand for according to the presentation?**

- A) JavaScript XML
- B) Java Syntax Extension
- C) JSON XML Script
- D) JavaScript XSLT

**2. How does JSX convert HTML tags written in JavaScript?**

- A) It converts HTML tags into React elements
- B) It compiles HTML directly into SQL queries
- C) It saves HTML tags as static CSS files
- D) It executes HTML tags inside a Web Worker

**3. How are JavaScript expressions embedded inside JSX?**

- A) Inside curly braces { }
- B) Inside double square brackets [[ ]]
- C) Inside percent signs % %
- D) Inside single quotes ' '

**4. What must wrap multi-paragraph HTML code in JSX to satisfy the 'One Top Level Element' rule?**

- A) A single parent element such as a <div> or a Fragment (<></>)
- B) Multiple ungrouped <p> tags at the root level
- C) A <script> tag
- D) A <style> tag

**5. Which syntax represents a Fragment in JSX?**

- A) <></>
- B) <frag></frag>
- C) [[]]
- D) <div></div> only

**6. Because JSX follows XML rules, how must an element like <input type="text"> be written?**

- A) <input type="text" />
- B) <input type="text"> without a slash
- C) <input type="text"></input> only
- D) <close input type="text">

**7. Why is className used instead of class in JSX?**

- A) Because JSX is rendered as JavaScript and class is a reserved word in JavaScript
- B) Because HTML no longer supports the class attribute
- C) Because className only works for inline styles
- D) Because class causes a CSS syntax error in browsers

**8. How are comments written inside JSX?**

- A) {/* */}
- B) <!-- -->
- C) // comment
- D) # comment

**9. How can a variable named x holding "myclass" be passed as a class attribute in JSX?**

- A) <h1 className={x}>Hello World</h1>
- B) <h1 className="x">Hello World</h1>
- C) <h1 className=[x]>Hello World</h1>
- D) <h1 className=$x>Hello World</h1>

**10. How are event attributes like onclick written in JSX?**

- A) In camelCase, such as onClick={myfunc}
- B) In all lowercase with quotes around the function call, such as onclick="myfunc()"
- C) With a leading hyphen, such as -onclick={myfunc}
- D) In all uppercase, such as ONCLICK={myfunc}

**11. How does JSX treat a boolean attribute like disabled when no value is passed, and how do you pass false?**

- A) Passing no value treats it as true; passing false requires an expression like disabled={false}
- B) Passing no value treats it as false; passing false uses disabled="no"
- C) Boolean attributes cannot be used in JSX
- D) disabled={true} and disabled={false} are ignored in JSX

**12. What does the JSX style attribute accept, and how are CSS property names formatted in it?**

- A) A JavaScript object with camelCased CSS property names (such as fontSize and backgroundColor)
- B) A plain CSS string separated by semicolons only
- C) An array of hex color strings
- D) A JSON file path

**13. Where should standard if statements be placed relative to JSX, or what can be used directly inside JSX?**

- A) Write if statements outside of JSX code, or use ternary expressions inside JSX
- B) Write full if/else blocks directly inside <h1> tags
- C) Use switch statements inside attribute names
- D) Standard if statements are not supported in React at all

**14. What naming rule applies to React component names?**

- A) The component's name MUST start with an uppercase letter
- B) The component's name MUST start with a lowercase letter
- C) The component's name MUST end with 'Component'
- D) The component's name MUST contain a hyphen

**15. How are arguments passed into a React component as props?**

- A) As HTML attributes on the component tag, such as <Car color="red"/>
- B) As global window variables
- C) Through CSS custom properties
- D) Inside package.json scripts


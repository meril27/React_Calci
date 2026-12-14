# Ex04 Simple Calculator - React Project
## Date: 07.12.2026
## Name : Meril Goldlina A
## Reg No : 212224040189

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM

### App.jsx

```jsx


import React from "react";
import Calculator from "./Calculator";

function App() {
    return (
        <div>
            <Calculator />
        </div>
    );
}

export default App;


```
Calculator.jsx
```jsx


import React, { useState } from "react";
import "./Calculator.css";

function Calculator() {
    const [display, setDisplay] = useState("");

    const handleClick = (value) => {
        if (display === "Error") {
            setDisplay(value);
        } else {
            setDisplay(display + value);
        }
    };

    const clearDisplay = () => {
        setDisplay("");
    };

    const calculate = () => {
        try {
            if (!/^[0-9+\-*/.() ]+$/.test(display)) {
                setDisplay("Error");
                return;
            }

            const result = Function(
                '"use strict"; return (' + display + ')'
            )();

            setDisplay(
                Number.isFinite(result) ? String(result) : "Error"
            );
        } catch {
            setDisplay("Error");
        }
    };

    const buttons = [
        "7", "8", "9", "/",
        "4", "5", "6", "*",
        "1", "2", "3", "-",
        "0", ".", "C", "+",
    ];

    return (
        <div className="calculator-page">
            <div className="calculator">
                <h2>CALCULATOR</h2>
                <p className="subtitle">Simple calculations, made easy.</p>

                <input
                    type="text"
                    className="display"
                    value={display}
                    readOnly
                    placeholder="0"
                />

                <div className="button-grid">
                    {buttons.map((btn) => (
                        <button
                            key={btn}
                            className={
                                btn === "C"
                                    ? "clear"
                                    : ["+", "-", "*", "/"].includes(btn)
                                    ? "operator"
                                    : "number"
                            }
                            onClick={() =>
                                btn === "C"
                                    ? clearDisplay()
                                    : handleClick(btn)
                            }
                        >
                            {btn === "*" ? "×" : btn === "/" ? "÷" : btn}
                        </button>
                    ))}

                    <button
                        className="equal"
                        onClick={calculate}
                    >
                        =
                    </button>
                </div>
            </div>
        </div>
    );
}

export default Calculator;

```
### Calculator.css
```css


* {
    box-sizing: border-box;
}

.calculator-page {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #171329, #30234d, #171329);
    font-family: Arial, sans-serif;
    padding: 20px;
}

.calculator {
    width: 340px;
    padding: 28px;
    background: #211b35;
    border: 1px solid #59447c;
    border-radius: 22px;
    box-shadow: 0 15px 40px rgba(0, 0, 0, 0.4);
}

.calculator h2 {
    color: #d8b4fe;
    text-align: center;
    letter-spacing: 3px;
    margin-bottom: 8px;
}

.subtitle {
    color: #aaa0bd;
    text-align: center;
    font-size: 12px;
    margin-bottom: 25px;
}

.display {
    width: 100%;
    height: 70px;
    background: #130f20;
    border: 1px solid #59447c;
    border-radius: 12px;
    color: #ffffff;
    font-size: 28px;
    text-align: right;
    padding: 15px;
    margin-bottom: 20px;
    outline: none;
}

.button-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
}

.button-grid button {
    height: 58px;
    border: none;
    border-radius: 12px;
    font-size: 20px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.2s;
}

.number {
    background: #39304e;
    color: #ffffff;
}

.operator {
    background: #7548a8;
    color: white;
}

.clear {
    background: #d65b79;
    color: white;
}

.equal {
    grid-column: span 4;
    background: #c084fc;
    color: #21132f;
    font-size: 25px !important;
}

.button-grid button:hover {
    filter: brightness(1.2);
    transform: translateY(-2px);
}

@media (max-width: 400px) {
    .calculator {
        width: 100%;
        padding: 20px;
    }
}


```


## OUTPUT

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c7ff0722-6462-4f03-a4df-bd11f1bd224d" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/1682c012-901d-468c-b59f-75231339127e" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/8756f044-30ef-4b94-b32b-600475c6cf23" />




## RESULT
The program for developing a simple calculator in React.js is executed successfully.

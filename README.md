# Ex06 BMI Calculator
## Date: 08/12/2026

## AIM
To create a BMI calculator using React Router 

## ALGORITHM
### STEP 1 State Initialization
Manage the current page (Home or Calculator) using React Router.

### STEP 2 User Input
Accept weight and height inputs from the user.

### STEP 3 BMI Calculation
Calculate the BMI based on user input.

### STEP 4 Categorization
Classify the BMI result into categories (Underweight, Normal weight, Overweight, Obesity).

### STEP 5 Navigation
Navigate between pages using React Router.

## PROGRAM
### App.jsx
```.jsx

import React from "react";
import { Routes, Route } from "react-router-dom";
import Home from "./Home";
import Calculator from "./Calculator";

function App() {
    return (
        <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/calculator" element={<Calculator />} />
        </Routes>
    );
}

export default App;

```

### main.jsx
```.jsx

import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";
import "./style.css";

ReactDOM.createRoot(document.getElementById("root")).render(
    <BrowserRouter>
        <App />
    </BrowserRouter>
);

```

### Home.jsx
```.jsx

import React from "react";
import { Link } from "react-router-dom";

function Home() {
    return (
        <div className="home">
            <h1>BMI Calculator</h1>
            <p>Check your Body Mass Index easily.</p>
            <Link to="/calculator">
                <button>Calculate BMI</button>
            </Link>
        </div>
    );
}

export default Home;

```

### Calculator.jsx
```.jsx

import React, { useState } from "react";
import { Link } from "react-router-dom";

function Calculator() {
    const [weight, setWeight] = useState("");
    const [height, setHeight] = useState("");
    const [bmi, setBmi] = useState(null);
    const [category, setCategory] = useState("");

    const calculateBMI = () => {
        let w = Number(weight);
        let h = Number(height) / 100;

        if (w <= 0 || h <= 0 || !weight || !height) {
            alert("Please enter valid weight and height");
            return;
        }

        let result = w / (h * h);
        setBmi(result.toFixed(2));

        if (result < 18.5)
            setCategory("Underweight");
        else if (result < 25)
            setCategory("Normal Weight");
        else if (result < 30)
            setCategory("Overweight");
        else
            setCategory("Obesity");
    };

    const clear = () => {
        setWeight("");
        setHeight("");
        setBmi(null);
        setCategory("");
    };

    return (
        <div className="container">
            <h1>BMI Calculator</h1>

            <input
                type="number"
                placeholder="Weight (kg)"
                value={weight}
                onChange={(e) => setWeight(e.target.value)}
            />

            <input
                type="number"
                placeholder="Height (cm)"
                value={height}
                onChange={(e) => setHeight(e.target.value)}
            />

            <button onClick={calculateBMI}>Calculate</button>
            <button onClick={clear}>Clear</button>

            {bmi !== null && (
                <div className="result">
                    <h2>Your BMI: {bmi}</h2>
                    <h3>Category: {category}</h3>
                </div>
            )}

            <Link to="/">
                <button className="back">Back to Home</button>
            </Link>
        </div>
    );
}

export default Calculator;

```

### style.css
```.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #e2e8f0;
}

.home, .container {
    width: 350px;
    margin: 100px auto;
    padding: 30px;
    background: #1e293b;
    color: white;
    text-align: center;
    border-radius: 12px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.2);
}

h1 {
    margin-bottom: 20px;
}

p {
    margin-bottom: 20px;
}

input {
    width: 100%;
    padding: 12px;
    margin: 10px 0;
    border: none;
    border-radius: 6px;
    font-size: 16px;
}

button {
    padding: 12px 18px;
    margin: 8px 4px;
    background: #2563eb;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 15px;
}

button:hover {
    background: #1d4ed8;
}

.result {
    margin-top: 20px;
    padding: 15px;
    background: #334155;
    border-radius: 8px;
}

.result h3 {
    margin-top: 10px;
    color: #60a5fa;
}

.back {
    margin-top: 20px;
    background: #475569;
}

@media (max-width: 450px) {
    .home, .container {
        width: 90%;
        margin: 60px auto;
    }
}

```

## OUTPUT
### Home page:
<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/ceb52cbe-7002-4ecd-91e6-8ed0c8df9447" />

### Calculator page:
<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/036a6ce6-2f08-4b68-bb1e-352027df3ec6" />

<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/a9a255af-f7a3-4cd1-bd7d-4af00bb5e45f" />


## RESULT
The program for creating BMI Calculator using React Router is executed successfully.

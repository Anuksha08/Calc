# Ex.06 Design of a Standard Calculator
## Date:17/11/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
   ~~~ button:hover {
        background-color: #555;
    }

    .operator {
        background-color: #ff9500;
    }

    .clear {
        background-color: #d9534f;
    }

    .delete {
        background-color: #666;
    }

    .equals {
        background-color: #ff9500;
        grid-row: span 2;
        height: auto;
    }

    .zero {
        grid-column: span 2;
    }
    </style>
</head>
<body>
   <div class="calculator">

    <div class="display">
        <div id="input">0</div>
        <div id="result">0</div>
    </div>

    <div class="buttons">

        <button class="clear" onclick="clearDisplay()">C</button>
        <button class="delete" onclick="deleteLast()">DEL</button>
        <button class="operator" onclick="appendValue('/')">÷</button>
        <button class="operator" onclick="appendValue('*')">×</button>

        <button onclick="appendValue('7')">7</button>
        <button onclick="appendValue('8')">8</button>
        <button onclick="appendValue('9')">9</button>
        <button class="operator" onclick="appendValue('-')">−</button>

        <button onclick="appendValue('4')">4</button>
        <button onclick="appendValue('5')">5</button>
        <button onclick="appendValue('6')">6</button>
        <button class="operator" onclick="appendValue('+')">+</button>

        <button onclick="appendValue('1')">1</button>
        <button onclick="appendValue('2')">2</button>
        <button onclick="appendValue('3')">3</button>
        <button class="equals" onclick="calculate()">=</button>

        <button class="zero" onclick="appendValue('0')">0</button>
        <button onclick="appendValue('.')">.</button>

    </div>
</div>

<script>

    let expression = "";

    let input = document.getElementById("input");
    let result = document.getElementById("result");

    // Update display
    function updateDisplay() {

        input.innerText = expression || "0";

        if (!expression || /[+\-*/.]$/.test(expression)) {
            result.innerText = "0";
            return;
        }

        try {
            if (!/^[0-9+\-*/.() ]+$/.test(expression)) {
                throw new Error("Invalid input");
            }

            let answer = eval(expression);

            if (!Number.isFinite(answer)) {
                result.innerText = "Error";
            }
            else {
                result.innerText =
                    Number(answer.toFixed(8)).toString();
            }

        }
        catch {
            result.innerText = "Error";
        }
    }

    // Add values
    function appendValue(value) {

        if (/[+\-*/]/.test(value)) {

            if (expression === "" && value !== "-") {
                return;
            }

            if (/[+\-*/]$/.test(expression)) {
                expression = expression.slice(0, -1);
            }

            expression += value;
        }

        else if (value === ".") {

            let currentNumber =
                expression.split(/[+\-*/]/).pop();

            if (currentNumber.includes(".")) {
                return;
            }

            expression += value;
        }

        else {
            expression += value;
        }

        updateDisplay();
    }

    // Clear display
    function clearDisplay() {
        expression = "";
        updateDisplay();
    }

    // Delete last value
    function deleteLast() {
        expression = expression.slice(0, -1);
        updateDisplay();
    }

    // Calculate result
    function calculate() {

        if (!expression || /[+\-*/.]$/.test(expression)) {
            result.innerText = "Error";
            return;
        }

        try {

            if (!/^[0-9+\-*/.() ]+$/.test(expression)) {
                throw new Error("Invalid input");
            }

            let answer = eval(expression);

            if (!Number.isFinite(answer)) {
                result.innerText = "Cannot divide by zero";
                return;
            }

            expression =
                Number(answer.toFixed(8)).toString();

            updateDisplay();

        }
        catch {
            result.innerText = "Error";
        }
    }

    updateDisplay();

</script>


</body>
~~~
## OUTPUT:
<img width="748" height="488" alt="{AFD3BE39-3887-486B-A63F-10AB0133EDF8}" src="https://github.com/user-attachments/assets/d2e723d9-a41f-4530-a404-8f5c3a0719ce" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.

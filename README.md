# Ex.06 Design of a Standard Calculator
## Date:14/12/2026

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
```
<h2>Simple Calculator</h2>

<div class="calculator">

    <input type="text" id="display" readonly>

    <br>

    <button onclick="clearDisplay()">C</button>
    <button onclick="appendValue('/')">/</button>
    <button onclick="appendValue('*')">*</button>
    <button onclick="appendValue('-')">-</button>

    <br>

    <button onclick="appendValue('7')">7</button>
    <button onclick="appendValue('8')">8</button>
    <button onclick="appendValue('9')">9</button>
    <button onclick="appendValue('+')">+</button>

    <br>

    <button onclick="appendValue('4')">4</button>
    <button onclick="appendValue('5')">5</button>
    <button onclick="appendValue('6')">6</button>
    <button onclick="calculate()">=</button>

    <br>

    <button onclick="appendValue('1')">1</button>
    <button onclick="appendValue('2')">2</button>
    <button onclick="appendValue('3')">3</button>
    <button onclick="appendValue('0')">0</button>

    <br>

    <button onclick="appendValue('.')">.</button>

</div>

<script src="script.js"></script>
```
## OUTPUT:
<img width="868" height="427" alt="Screenshot 2026-12-14 083138" src="https://github.com/user-attachments/assets/3a9452e2-4d68-46cb-acd2-b7d55f717bab" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.

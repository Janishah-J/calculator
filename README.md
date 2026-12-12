# Ex.No:06 JavaScript Calculator
## Date:07/12/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```calculator.html
<html>
    <head>
        <title>Calculator</title>
        <script src="calculator.js"></script>
        <link href="calculator.css" rel="stylesheet">
    </head>
    <body>
        <div class="calculator">
            <input type="text" id="t1" disabled>
            <br><br>
            <button onclick="AC()">AC</button>
            <button onclick="AppendNumber('1')">1</button>
            <button onclick="AppendNumber('2')">2</button>
            <button onclick="AppendOperator('*')">X</button>
            <br><br>
            <button onclick="AppendNumber('3')">3</button>
            <button onclick="AppendNumber('4')">4</button>
            <button onclick="AppendNumber('5')">5</button>
            <button onclick="AppendOperator('/')">/</button>
            <br><br>
            <button onclick="AppendNumber('6')">6</button>
            <button onclick="AppendNumber('7')">7</button>
            <button onclick="AppendNumber('8')">8</button>
            <button onclick="AppendOperator('+')">+</button>
            <br><br>
            <button onclick="AppendNumber('9')">9</button>
            <button onclick="AppendNumber('0')">0</button>
            <button onclick="AppendOperator('-')">-</button>
            <button onclick="result()">=</button>
        </div>
    </body>
</html>

calculator.css
body
{
    display: flex;
    align-items: center;
    background-color: lightpink;
    justify-content: center;
}
.calculator
{
    border: dashed skyblue;
    border-width: 5px;
    border-radius: 20px;
    padding: 10px;
    width: 250px;
    height: 280px;
    text-align: center;
    background-color: lavender;
}
input
{
    width: 250px;
    height: 50px;
    font-size: 20px;
    border-radius: 30px;
    border-width: 5px;
    background-color: lightgreen;
    color: black;
}
button
{
    width: 50px;
    height: 30px;
    border-radius: 20px;
    background-color: orange;
    color: rgb(38, 16, 243);
    font-size: 20px;
}
button:hover
{
    background-color: brown;
} 

calculator.js
function AppendNumber(x)
{
    document.getElementById('t1').value+=x;
}
function AppendOperator(y)
{
    document.getElementById('t1').value+=y;
}
function AC()
{
    document.getElementById('t1').value="";
}
function result()
{
    var expr=document.getElementById('t1').value;
    document.getElementById('t1').value=eval(expr);
}
```

## OUTPUT
<img width="1272" height="592" alt="Screenshot 2026-12-12 125720" src="https://github.com/user-attachments/assets/9c14bfa4-929d-448d-a76a-8a1cfb7ddf52" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

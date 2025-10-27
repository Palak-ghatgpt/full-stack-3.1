<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>8051 Addition Example</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
    }
    pre.code {
      background-color: #f4f4f4;
      border: 1px solid #ccc;
      padding: 10px;
      overflow: auto;
    }
    h1 {
      color: #333;
    }
  </style>
</head>
<body>
  <h1>8051 Addition Example in C++</h1>
  <p>Below is the code snippet:</p>
  <pre class="code">
#include &lt;stdint.h&gt;

// assume we have some memory map; here just a variable in internal RAM
volatile uint8_t result_at_0x50 __attribute__((at(0x50)));  // adjust attribute as per compiler

int main()
{
    uint8_t a = 0x05;    // example value
    uint8_t b = 0x07;    // example value
    uint8_t sum = a + b;
    result_at_0x50 = sum;  // store result

    while (1) {
        // maybe idle / loop forever
    }

    return 0;
}
  </pre>
  <p>You can modify the values <code>a</code> and <code>b</code>, or change the memory address (<code>0x50</code>) as required for your question.</p>
</body>
</html>


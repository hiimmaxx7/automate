---
description: Run JavaScript code on the current page.
---

# Execute JS code

Execute JS code is a powerful action that allows you to deeply intervene in the browser by directly running JavaScript (JS) code on the current webpage. This action helps you handle complex logic algorithms, perform mathematical calculations, extract advanced data, or execute interactive operations that conventional No-code blocks do not support.

🎥 Watch the tutorial video: [Here](https://youtu.be/I4-kZ7repv8).

#### Configuration parameters
* Path to js file or code: You can write/paste the JavaScript code directly into this box, or enter the absolute path to a `.js` file stored on your computer.
* Output variable: The variable name of GPM Automate to capture the returned value after the JS code runs.

#### ⚠️ Key notes when writing JS code in GPM Automate:

1. The `return` statement is mandatory: For the GPM Automate system to receive the processing result from the code and store it in the output variable, you must add the `return` statement at the end of the JS code. Without `return`, the output variable will receive an empty value (`undefined`). If your JS code does not need to return any value, then the `return` statement is not necessary.
2. This action **must** be placed within the Main logic block, similar to running JS code in the browser's Dev tools. You can test your JS code in Dev tools before using it in Automate.
3. The rule for embedding Automate variables into JS: You can call previously stored GPM Automate variables within the JS code block using the syntax `$variable_name`.
   * For number variables (Number): You can write directly (Example: `const index = $index;`).
   * For string variables (String): You must wrap the variable in single quotes `'...'`, double quotes `"..."`, or preferably backticks `` `...` `` to avoid breaking the code format when the string contains whitespace or special characters, for example: ``const str = `$postContent`;``.
4. The result is taken right away, with no waiting: Do not use `fetch()`, `async/await` or `setTimeout` to get the return value, because GPM Automate has already read the result by then (the variable will be empty). If your code clicks something or starts a task that takes time, add a [Delay](../workflow/delay.md) action right after it.
5. Put `return` at the outermost level: Do not wrap your code in a self-running function like `(function(){ ... })()` and `return` inside it, because the result will not reach the variable. The right way: `function getResult(){ ... } return getResult();`.

#### Practical example: Extracting a character based on the specified position (Index)

Suppose in your GPM Automate scenario, you already have 2 variables:

* The variable `$str` is storing the string: `Hello, world!`
* The variable `$index` is storing the number: `7`

You want to use JavaScript to retrieve the character at the 7th position in the above string (the desired result is the letter `w`) and store it in the `$charResult` variable of Automate. You will configure the Execute JS code action as follows:

* Output variable: `charResult`
* The content of the JS code:

```
const str = `$str`;
const index = $index;
const char = index >= 0 && index < str.length ? str[index] : "Invalid index";

return char;
```

Operational logic: The system will load the string `Hello, world!` and the number `7` into the code, run the validity check algorithm for the position, and extract the character. The `return char;` statement at the end will push the letter `w` out and load it directly into the `$charResult` variable for you to use in subsequent actions.

<figure><img src="../../.gitbook/assets/js-01.png" alt=""><figcaption></figcaption></figure>
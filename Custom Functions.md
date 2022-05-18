# Custom Functions

### In arduStack, you can create your own functions to manage repeating code blocks.
At the moment, functions cannot take arguments!

### To create a function, use the following syntax:

    myFunction >
        d_write on 5 .
    end    //arduStack
Result:

    void myFunction() {
        digitalWrite(5, HIGH);
    }   //Arduino C++

### To invoke a function, use the following syntax:

    myFunction | .  //arduStack

Result:

    myFunction();   //Arduino C++
# Setup and Loops

### There are two loop types currently available in arduStack.
- The Arduino loop() function:
    ```
    loop
        <...>
    end   //arduStack
    ```
    Result:

    ```
    void loop() {
        <...>
    }   //Arduino C++
    ```
- The Arduino setup() function:
    ```
    setup
        <...>
    end   //arduStack
    ```
    Result:

    ```
    void setup() {
        <...>
    }    //Arduino C++
    ```
### Usage
- The Arduino setup() function is called once when the Arduino starts.
- The Arduino loop() function is used to execute code in a loop forever after setup() has finished.
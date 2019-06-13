### [library/Shell/Shell.cpp](https://github.com/nhstaple/EulShell/blob/develop/library/Shell/Shell.cpp)

# Shell - The application interface for [`EulShell`](https://github.com/nhstaple/EulShell/wiki/EulShellClass).

This object abstracts all the logic required to run a shell. Interface is subject to change. To see legacy versions click on their links at the bottom of the file.

### [**v0.0.0**](https://github.com/nhstaple/EulShell/releases/tag/v0.0.0)

```cpp
class Shell
{
public:
    // Constructs the shell.
    Shell(const string &n, const string &t)
    : appName(n), token(t) { }

    // Runs the program infinitely until the user notifies an exit.
    virtual int execute() = 0;
    // Exits the shell.
    virtual int exit();

protected:
/** Methods **/
    // Sets up all the interal data for the shell.
    virtual int initialize();
    // Prints the welcome info on the entry.
    virtual void welcome();
    // Prints the prompt, ie token followed by the input.
    virtual void prompt();
    // Unitiliaze.
    virtual int unitiliaze();

/** Variables **/
    // The name of the shell.
    string appName;
    // The prompt printed before user input. For example, BASH.token = "$"
    string token;
    // Used for buffering the console output.
    // Default buffer.
    const string DEF_BUFF = "* ";
    // Output buffer. Used for descriptions, process messages, etc.
    const string OUT_BUFF = "< ";
    // Used to pad debugging statements.
    const string DBG_BUFF = "@ ";
};
```

# Legacy
none
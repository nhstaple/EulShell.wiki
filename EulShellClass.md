### [library/Shell/EulShell.cpp](https://github.com/nhstaple/EulShell/blob/develop/library/Shell/EulShell.cpp)

# Shell - The application interface for [`EulShell`](https://github.com/nhstaple/EulShell/wiki/EulShellClass).

This object abstracts all the logic required to run a shell. Interface is subject to change. To see legacy versions click on their links at the bottom of the file.

**v0.0.1**

```cpp
class EulShell : public Shell
{
public:
    // Constructs the shell and initializes the shell.
    EulShell(const std::string &n, const std::string &t)
    : Shell(n, t) { initialize(); }

    // Runs the program infinitely until the user notifies an exit.
    int execute() override;

private:
/** Methods **/
    // Sets up all the internal data for the shell.
    int initialize() override;
    // Frees all allocated data.
    int unitiliaze() override;
};
```

### Inherited from [`Shell`](https://github.com/nhstaple/EulShell/wiki/Shell)
```cpp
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
```

# Legacy
none
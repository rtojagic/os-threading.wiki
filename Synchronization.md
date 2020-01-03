# Synchronization

## *volatile* Modifier

The **volatile** keyword is used on member variables to force individual threads to <u>reread</u> the variable's value from shared memory every time the variable is accessed. This way thread's private memory is now kept in sync with the *shared* memory, in fact, **volatile** forbids Java VM to keep private copies (to cache the variable) of the variable and instead enforces the direct work with the shared copy.

This resolves the memory consistency issues for <u>prime atomic</u> operations.

This is explored in more detail in the example, where we create two thread classes: one that represents the Santa and the other that represents a kid waiting for a present. 

*Examples can be found in the repository.*
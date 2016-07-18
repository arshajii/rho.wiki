## Download and Compile

This should be fairly straightforward:

    $ git clone https://github.com/arshajii/rho
    $ cd rho
    $ make


## Run

Rho code can be compiled and run directly from source with one invocation of the Rho binary:

    $ rho myprogram.rho

Or, it can be compiled to produce a `.rhoc` file:

    $ rho -c myprogram.rho  # produces myprogram.rhoc

which can then be executed itself:

    $ rho myprogram.rhoc

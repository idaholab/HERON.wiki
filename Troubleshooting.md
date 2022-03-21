# GLPK Solver Errors
When using the Pyomo dispatcher on Windows, HERON by default uses the GLPK solver. This solver can at times fail to find a solution to an optimization problem when other solvers are successful. An example of this is the storage integration test located at `~/HERON/tests/integration_tests/workflows/storage`. HERON sets up the Pyomo model correctly, however, the solver fails to find a solution. This model can be written to a file (`.lp` or `.nl`) before an attempted solution with the GLPK solver. Using the command line interface of other solvers like CBC or IPOPT, the saved file can be loaded and successfully solved.

Installing the CBC solver will enable similar behavior to Mac and Linux environments. An installer for Windows that takes care of setting the `Path` environment variable can be found here: [https://www.coin-or.org/download/binary/OptimizationSuite/](https://www.coin-or.org/download/binary/OptimizationSuite/). The `COIN-OR-1.8.0-win32-msvc12.exe` installer requires Visual Studio as seen here: [https://coin-or.github.io/user_introduction.html#installers-and-packages](https://coin-or.github.io/user_introduction.html#installers-and-packages). Once CBC has been installed and the `Path` environment variable has been set, set the `<solver>` subnode of the HERON input file to `cbc`:

```
<Case>
    ...
    <dispatcher>
        ...
        <pyomo>
            <solver>cbc</solver>
        </pyomo>
    </dispatcher>
</Case>```
# `exhaust.py`

`exhaust.py` runs through the entire lineup of toolchains and projects, saving the stats and reporting the success or failure of each run. You can also specify a single toolchain and/or project, to run only the builds that match the toolchain and/or project. 

It makes the list of run by iterating through the `src` directory, and it prints the success or failure of each by iterating through the `build` directory.

Below is an example run of `exhuast.py`, specifying the `vpr` toolchain.
```

```
So, running `exhaust.py` is pretty straightforward, but there are a few arguments that are explained below.
***

### Basic Arguments
These arguments are not required, but can be used to specify qualifiers about the type of builds you want to be run.

`--project` - Only this project will be used

`--toolchain` - Only this toolchain will be used
***

### Extra Arguments
These arguments enhance/modify the normal run.

`--verbose` - Turns on a logger that prints messages during the run to help with debugging.

`--parameters` - 

`--fail` - 
***

### Directory Arguments

`--out-prefix` - This argument changes the folder to which you save the build details. The default is the `build` directory. But if you put `--out-prefix build/exhuast_runs`, then it will save the project files to the `build/exhuast_runs` directory. This looks like a great way to split up runs into organized categories and to avoid 

***

### Build Arguments

The two commands below allow you to specify a name to differentiate from a previous run.

`--build_type` - gives the project a name

`--build` - gives the project a number (really just another name). 
***
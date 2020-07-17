# Installing fpga-tool-perf
#### The Simple Commands:
```
git clone https://github.com/symbiflow/fpga-tool-perf
cd fpga-tool-perf
make conda
source env.sh
pip install -r conf/requirements.txt
```
P.S. The Vivado toolchain may not work until you specify the location of Vivado's `settings64.sh` file. For example:
```
export VIVADO_SETTINGS=/home/student/Xilinx_2017.2/Vivado/2017.2/settings64.sh
```
***
#### The Detailed Explanation:
#### *Step 1.* 
`cd` to the location you would like and then clone the repository. For Example:
```
cd ~
git clone https://github.com/symbiflow/fpga-tool-perf
```
#### *Step 2.* 
From there, enter the directory and run `make conda`. This will install Miniconda within the `fpga-tool-perf/env` directory and create an environment called `fpga-tool-perf-env`, populating it with all the needed packages (from default channels and from symbiflow). This will take some time. For Example:
```
cd fpga-tool-perf/
make conda
```
#### *Step 3.* 
If vivado is not saved to the default location `/opt/Xilinx/Vivado/2017.2/settings64.sh`, then export the path to your Vivado `settings64.sh` file under the name `VIVADO_SETTINGS`. For Example:
```
export VIVADO_SETTINGS=/home/student/Xilinx_2017.2/Vivado/2017.2/settings64.sh
```
You may consider adding that line to your `.bashrc` file. 
#### *Step 4.* 
Activate the environment that has been created. This can be done by running `conda activate fpga-tool-perf-env`, but `env.sh` has been prepared to do that among other things, so just run `source env.sh`. 

Then run `pip install -r requirements.txt`. There appears to be a bug causing these packages (or maybe just some of them) to not install. This may take a few minutes. For Example:
```
source env.sh
pip install -r conf/requirements.txt
```

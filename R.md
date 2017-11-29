# Starting R
To start the command line version of R-3.4.2

            module load gcc/6.2.1
            module load R/3.4.3
            R

* Note. If a different version of gcc is loaded, you must unload it before typing the above commands. For example,

           module unload gcc

[Back to Software](https://github.com/UCL/ECON-CLUSTER/wiki/Software)
# Package installation failed
If package installation fails, try the following:
1. create new file `~/.R/Makevars` with the following content

         CFLAGS = -std=gnu99

[back to main R page](https://github.com/UCL/ECON-CLUSTER/wiki/R)
# General

Note that you can generally add `-y` to avoid prompts for confirmation if using these in shell scripts.

Full docs at: https://conda.io/docs/commands.html#conda-general-commands .

```bash
## list environments
conda info --envs         # list environments

## switch environments (without `source` if you use CMD or PowerShell)
source activate myenv1    # activate envronment
source deactivate myenv1  # deactivate environment
                          # (!on Windows & Git Bash this may require a Bash restart afterwards!)


## create environments
conda create -n myenv1 python      # create environment (empty, using default python version)
                                   # !! you DO need the `python` there if you want an *empty*
                                   #    environment, otherwise the system packages will be included
                                   #    (and yeah, this is NOWHERE in the official documentation)
    
conda create -n myenv1             # create env with default python and global packages included
                                   # (!probably NOT what you want!)

conda create -n myenv1 python=2.7  # create empty env using specific python version

conda create -n myenv python django otherpackage  # create empty env with default python version
                                                  # and install packages `django` and `otherpackage`


## remove environment
conda remove -n myenv1 --all
```

# Windows tips

Generally after `source deactivate` on Bash on Windows, Bash is left in a messed up state, with `conda` not in the path. Simplest solution is to restart shell...
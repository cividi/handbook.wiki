Repository can be found [here](https://github.com/cividi/taw).

The aim is to have maintainable workflow, with flexibility to the future with adding new maps/config.   
Therefore, proposed architecture looks like this (now under development):   

1. `taw.py` - high level master workflow, easy to understand what steps/tasks need to be execute. Similar to this: [https://gist.github.com  /LordBastor/097f39a500be9346413d064f12fa675d#file-flow-py](https://gist.github.com/LordBastor/097f39a500be9346413d064f12fa675d#file-flow-py)
2. `util` - local library. In this folder it can be found definition of tasks (class of Prefect Task). Similar to this: [https://gist.github.com/LordBastor/9dd64cef3cc69c3f987d0f341e39af2e](https://gist.github.com/LordBastor/9dd64cef3cc69c3f987d0f341e39af2e)
3. `config_map` - yaml file, that contains all necessary to parameters of the map (from old approach: default_dic, dataflows flows, etc).  
4. find place where self-defined functions live  

`util` is divided to 3-4 python files (so far): preparation.py, extract.py. transform.py and load.py, in which is definition of tasks according to which part of taw's pipeline they belong.

`taw.py` dependencies:
- [fricitonless framework ](https://framework.frictionlessdata.io/)
- [datasette](https://datasette.io/) 
- [Prefect](https://www.prefect.io/)
- _(list other dependencies here)_

## TAW Tasks
### 1. Loading part
- `GetConfig()`--> take name of the map, load `config.yaml`
- `CreateRequestDir()` --> create project directory, where all files created during `taw` would be stored 

### 2. Extract part
- `Fetch()` --> from where I should get data? (database, url, ....) and get data accordingly
            --> validation steps here (?)
- `Extract` --> data to sqlite --> sqlite to datasette --> query through defined url from datasette, publish

#### Contribution:  
How one can contribute to the project, aka add their map/analysis?
Before getting started, make sure that you have installed the requirements listed on the main page.

In order to run the scripts, please follow the respective instructions.

## Change to the Correct Directory (Demo 0)
```shell
cd robotics-workshop   # Change directory to the cloned repository
pipenv shell   # Activate robotics-workshop virtual environment
```

## Dijkstra Search (Demo 1)
Running the following script pops up a graphical window showing a demo for the Dijkstra search algorithm:
```shell
python motion_planning/scripts/dijkstra.py
```

## A-Star Search (Demo 2)
Running the following script pops up a graphical window showing a demo for the A-Star search algorithm:
```shell
python motion_planning/scripts/a_star.py
```

## Path-Planning (Demo 3)
Running the following script pops up a graphical window showing a demo for path-planning, where a temporary goal is calculated and A-Star is used to determine a path to it:
```shell
python motion_planning/scripts/path_planning.py
```

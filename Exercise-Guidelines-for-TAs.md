This repository is a "super repository", holding each individual exercise as a git submodule. It should not hold any files related to the exercises itself, but rather pointers to a specific version of an exercise repository. This allows us to keep track of previous editions of the course. This also means that you can freely change the individual exercise repositories (and even replace them completely), as no previous edition of the course will be affected.

* **Exercise Repository**: `boot`, `intro_dl`, `intro_ml`, etc. Those are the repositories for the individual exercises.
* **Super Repository**: `DL-MBL-2021`, `DL-MBL-2022`, etc. This is a collection of references to specific versions of the exercises used in that year.

You can work on your specific exercise directly in the submodule (e.g., [this repository](https://github.com/dlmbl/intro_dl) for the Intro to DL exercise). You don't even have to check out this super repository for that.

Once you are happy with your exercise, **push your changes to the master branch of the exercise** (i.e., `git push` from the exercise repository).

Once the exercise is updated, include it into this super repository:

1. Changing into the exercise subdirectory (e.g., `cd 02_intro_dl`).
2. Check out the version of the exercise you want (e.g., `git checkout main; git pull`). This should be the version you pushed earlier.
3. Return to the super repository (`cd ..`).
4. Update the pointer to the exercise (e.g., `git add 02_intro_dl; git commit -m 'Update exercise 2'`)

The following applies to individual exercises, i.e., the submodules.

### Exercise Files

Each exercise should contain at least three files:

* `README.md` contains very short setup instructions. Each exercise will be run in its own `conda` environment. The `README.md` should tell the students how to set this environment up, and how to start the jupyter session. See [here for an example](https://github.com/dlmbl/intro_dl/tree/4e714391bff833ed89fac7ba0c7502cbc9f588b9).
* `exercise.ipynb` is the exercise as a jupyter notebook. It should contain everything needed to understand and run the exercise. If additional python packages are needed that are more convenient to install via `pip`, they can be installed in the first cell of the exercise. This notebook should also download the data used in the exercise. Both can be done using the `!` construct, e.g., `!pip install zarr` or `!wget [...]` and `!unzip [...]` etc.
* `solution.ipynb` is the same as `exercise.ipynb`, but contains the solution.

Feel free to commit additional material to the exercise repositories, for example the lecture slides that accompany the exercise.

### Guidelines

Based on previous feedback, exercises should have well defined "checkpoints". At those checkpoints, we will walk the students through the solution up to this checkpoint. This ensures that everyone will be on the same page and we can discuss the solution and potential problems until this point. It is highly recommended to split the exercise into parts, corresponding to the checkpoints. Use the notebook's markdown to create sections and subsections. Make sure to have at least one checkpoint per hour of exercise.

Tasks for the students should be clearly stated. Please number the tasks so that we can easily refer to them.

As a general rule, clear the cells of the notebook before committing it to the exercise repository. For the solution notebook, you might include executed cells, as long as they do not contain too much data (please don't commit several pages of images, for example). Never commit executed cells that failed with an exception (e.g., because code is missing that the students have to fill in).

#### Programming Tasks

For the programming tasks, make sure the students have all the information available to solve it. If they have to use a particular library (e.g., `torch`), please point them to the relevant documentation. Please be mindful about the libraries or frameworks the students need to know to solve the task. Libraries like `torch`, `jax`, `numpy`, or `skimage` are fair. However, a custom library that will likely not be used by the students after the course should not be part of a programming exercise. It is okay to use it in your exercise, but the students should not have to learn how to extend it in order to finish the exercise.

Please provide some scaffolding for the programming task, for example:
```python
def load_image(path):
    '''Return a `numpy` array containing the image given at `path`.'''

    # TODO: insert your solution here!
    pass
```

#### Parameter Exploration Tasks

For parameter exploration tasks, each parameter should be clearly described. Give the students some intuition about what the parameter changes and what to expect.

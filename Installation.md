Please refer to [[Useful resources | Useful Resources]] for some tips if you are not familiar with the command line or GitHub.

1. If you just want to play around with the code and don't expect to save any edits back to the repository, then just press the green "Code" button on the main repository page and download the zip of all the files - this is the simpler option if you are not too familiar with git.

   Alternatively [fork and clone](https://docs.github.com/en/get-started/quickstart/fork-a-repo) this repository.

2. Having obtained a python distribution on your computer (if you are just starting out you may want to use [Anaconda](https://www.anaconda.com/download)), create a [Python environment](https://docs.python.org/3/tutorial/venv.html), create a [Python environment](https://docs.python.org/3/tutorial/venv.html),
   e.g. in `./env`:

    ```sh
    python3 -m venv ./env
    ```

3. Install the Python requirements:

    ```sh
    # Activate the Python environment
    . ./env/bin/activate
    # Install the requirements (run this in the main repository folder where requirements.txt is located)
    pip install -r ./requirements.txt
    ```

4. Run the Jupyter notebook use either:

    ```sh
    jupyter-lab
    ```
    
    or

    ```sh
    jupyter notebook
    ```
    (depending on the style of interface that your prefer)
    
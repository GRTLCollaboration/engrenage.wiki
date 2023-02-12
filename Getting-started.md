If you feel comfortable with the material in [[Background on Numerical Relativity | Background on Numerical Relativity]] and have reviewed the [[Technical details specific to BabyGRChombo | Technical details specific to BabyGRChombo]] you are ready to get started using the code. 

(Even if you don't feel 100% comfortable with the material above, I suggest you just get started with the code anyway as learning is a not a linear process. I learned a lot of what I know about GR from developing and using NR codes.)

## Installation

1. [Fork and clone](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
   this repository.
2. Create a [Python environment](https://docs.python.org/3/tutorial/venv.html),
   e.g. in `./env`:

    ```sh
    python3 -m venv ./env
    ```

3. Install the Python requirements:

    ```sh
    # Activate the Python environment
    . ./env/bin/activate
    # Install the requirements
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
    
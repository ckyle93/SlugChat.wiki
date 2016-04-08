Virtualenv creates an isolated python environment on your machine. this isolates your work and makes development easier by preventing dependency conflicts. When you set it up, you will create a directory with a custom name that contains a python executable that your project will use. Once setup, you can install other python software into the virtual environment without installing them system wide.

To set up a virtual environment:

    pip install virtualenv
    virtualenv -p python3 name_of_your_choosing
    source ./name_of_your_choosing/bin/activate

your bash shell will now look like:

    (name_of_your_choosing)$

To turn off the virtualenv just type 

    deactivate

and the shell will go back to normal. All your pip installed projects are only available when the venv is active. 
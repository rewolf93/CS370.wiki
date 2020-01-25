### Installing Python
1. Install [Python 3.8](https://www.python.org/downloads/)
1. Install your text editor of choice. [Visual Studio Code](https://code.visualstudio.com/download) and [PyCharm Community](https://www.jetbrains.com/pycharm/download/) are two that are recommended. PyCharm is an IDE which may help you learn Python faster.

### Establishing Virtual Environment
A Python virtual environment allows you to install packages needed for the project without changing your Python installation. This helps to prevent accidentally breaking other software that you have that depends on your Python installation.
1. cd into the project directory using the command-line of your choice.
1. Run the command `python -m venv venv`

### Running the Virtual Environment and Installing Packages
#### Linux
1. cd into `/CS370`
1. Run `./venv/Scripts/activate`

#### Windows
1. cd into `/CS370`
1. Run `. ./venv/Scripts/activate.cmd` or `. ./venv/Scripts/activate.ps1` depending on if you are in Command Prompt or PowerShell

#### Installing Requirements
1. Ensure that the virtual environment is running
1. Run `pip install -r requirements.txt`
## 1. Setting up the project

### Clone the muffin repo.
You're already here so you probably have the repo cloned. If you don't just run

```shell
git clone git@github.com:DavidKar1uk1/muffin.git
```

### Cd into the project folder.
CD into the newly cloned repo (which, again, you probably have done).

```shell
cd muffin
```

### Create an environment
It is recommended you create an environment to run your Python app on so as not to mess up your global Python config. To do this, run;

```shell
python3 -m venv venv/
```

or if you are running a distro where Python3 is the default Python version like Fedora, just run;

```shell
Python -m venv venv/
```

### Activate the environment
With your Python environment now set up, you need to activate it.

```shell
source /Path/to/project/venv/bin/activate # i.e Users/kkmurerwa/Coding/Kopokopo/muffin/venv/bin/activate
```

### Check if the environment was activated and is being used
Your terminal should change and you should see something like

```shell
venv >
```

If visual confirmation is not your cup of tea, you can run the following command. It should point to the Python version of your virtual environment

```shell
which Python
```

## 2. Install required packages
The Muffin app has two major dependencies - flask and k2-connect. Both need to be installed to run the app.

### Install Flask.
First install Flask.

```shell
pip install flask
```

### Install the K2 Connect SDK
You can then install the K2-Connect SDK.

```shell
pip install k2-connect
```

## 3. Run the Muffin app
Once all the setup is complete, can now run the app via the Python version installed in your environment

```shell
python app.py
```
Open the link provided once the shell command is executed. By default, it should open http://127.0.0.1:5000.

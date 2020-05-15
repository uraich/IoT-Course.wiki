# Compiling MicroPython
## Forcing the correct module versions 
When trying to compile the ESP32 port of MicroPython on an Ubuntu-20.04 system I see the following error: 
![compilation error](images/compileError.png)

As the message states we are running a version of `pyparsing` which is too recent for the ESP_IDF development environment and we must create a virtual environment for Python3 with an older version the `pyparsing`.

This is how I did it:

First I created a directory ~/pythonEnvironments in my home directory.
Then I created a virtual environment mp_env for MicroPython compilation:

python3 -m venv mp_env

Once the environment is created you can activate it:

source mp_env/bin/activate

In your new environment you can use pip to load the modules you need with the correct version numbers:

pip3 install pyparsing==2.3.1
pip3 install pyserial

If pip is not installed, install it with `sudo apt install pip3`

When this is accomplished compilation of MicroPython works as expected: 

![The virtual Python environment](images/virtualEnv.png)

As soon as you are done you can deactivate the environment and return to the standard Python environment with the `deactivate` command. 
# Freezing modules into the MicroPython binary 
 We want to give students easy access to drivers for the sensors we use during the course. If we compile and freeze these modules into the MicroPython binary, then these module are available for import without the necessity to upload them to the ESP32 before use. in addition this method frees valuable RAM space, a resource that is very scarce on the machine.

Freezing of MicroPython modules into the binary is pretty easy: We must simply copy the Python code into the ports/esp32/modules directory of the MicroPython source before compilation. Here is the list of additional modules that are currently included: 

![frozen MicroPython modules](images/modules.png)

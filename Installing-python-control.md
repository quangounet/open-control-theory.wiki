Python is a very powerful and widely-used programming language. We shall use Python (more precisely, a Python package called python-control) to perform control theory calculations and sketching. Besides control theory, Python can be used in many more applications, from mathematical calculations, to physics simulations, to physical robot control. I sincerely encourage you to learn Python, as it will be very useful for your future engineering career.

# Required software
- Python, see https://www.python.org/
- Python-control, see http://python-control.sourceforge.net/manual/

# Installation

## Mac
- Install the Anaconda distribution of Python 2.7 : https://www.continuum.io/downloads
- Open a terminal
- In the terminal, type `pip install control`

## Windows
- Install the Anaconda distribution of Python 2.7 : https://www.continuum.io/downloads
- Open Anaconda Prompt (from Start Menu)
- In the Anaconda Prompt, type `pip install control`

## Linux
- If you are smart enough to use Linux, you don't need instructions to install python-control ;)

# Running Python
## Mac
- Open a terminal
- In the terminal, type `ipython`

## Windows
- Open Anaconda Prompt (from Start Menu)
- In the Anaconda Prompt, type `ipython`

## Linux
- Open a terminal
- In the terminal, type `ipython`

# Test
Copy-paste the following into the ipython command prompt:
```python
from numpy import *
from pylab import * 
from control.matlab import *   
ion()
sys = tf([1,0],[1,2,5])
rvect, kvect = rlocus(sys, klist = arange(0,10,0.001))
```
If you see errors such as `unknown locale: UTF-8`, then exit ipython, copy-paste the following in your terminal, and run ipython again.
```
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
```
For other errors, try troubleshooting using Google first, and then consider sending me an email.

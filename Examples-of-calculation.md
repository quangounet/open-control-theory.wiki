## Loading basic packages
- Start ipython (see https://github.com/quangounet/open-control-theory/wiki/Installing-python-control)
- Copy-paste the following into the ipython command line:
```python
from numpy import * # package for numerical calculations
from pylab import * # package for graphics
from control.matlab import * # package for control theory calculations
ion() # display graphics automatically
```
## Polynomials
```python
from numpy.polynomial.polynomial import polyroots # import polyroots function
P = [3,3,1,4] # Define a polynomial P = 3 + 3x + x^2 + 4x^3 
              # (note the unusual order of the coefficients)
polyval(P,4) # Evaluate P(4)
polyval(P,2+3j) # Evaluate P(2+3j)
polyroots(P) # Find the roots of P
Q = polyder(P) # Compute Q = P'
polyroots(Q) # Find the roots of Q
```

## Root locus and Bode plot
```python
sys = tf([1,0],[1,2,5]) # Define a system with transfer function
                        # C/R = s/(s^2+2s+5)
                        # Note the usual order of the coefficients
rlocus(sys, klist = arange(0,10,0.001)) # Plot the root locus of the system
                                        # for K=0 to K=10 with 0.001 increment
```

## Bode plot
```python
sys = tf([1,0],[1,2,5]) # Same system as above
freq = logspace(-5,5,500) # Define the range of omega between 1e-5 and 1e5 and 500 sample points
bode(sys,freq,dB=True,deg=False) # Plot the Bode plots of the system
```

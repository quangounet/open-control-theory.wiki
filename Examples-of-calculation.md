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
D1 = poly1d([1,2,5]) # Define a polynomial D1 = s^2+2s+5 
D2 = poly1d([1,3,20]) # Define a polynomial D2 = s^2+3s+20
D = D1*D2 # Define a polynomial D = (s^2+2s+5)(s^2+3s+20)
N = poly1d([1,0.5]) # Define a polynomial N = s+0.5 
D.r # Find the roots of D
R = D*N.deriv()-N*D.deriv()
R.r # Find the roots of R
s1 = -1.29900707+3.10442853j
s2 = -2.32128078
s3 = 0.91929492
-D(s1)/N(s1)
-D(s2)/N(s2)
-D(s3)/N(s3)
```

## Root locus and Bode plots
```python
sys = tf(N.coeffs,D.coeffs) # Define a system with open-loop transfer function N/D
# sys = tf([1,0.5], [1,5,31,55,100]) # Enter the coefficients directly
rlocus(sys, klist = arange(0,200,0.01)) # Sketch the root locus of the closed-loop system
                                        # for K=0 to K=200 with 0.01 increment
freq = logspace(-5,5,500) # Define the range of omega 
                          # between 1e-5 and 1e5 and 500 sample points
bode(sys,freq,dB=True,deg=False) # Sketch the Bode plots of the system
```

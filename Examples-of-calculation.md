## Loading required packages
- Start ipython (see https://github.com/quangounet/open-control-theory/wiki/Installing-python-control)
- Copy-paste the following into the ipython command line:
```python
from numpy import * # package for numerical calculations
from pylab import * # package for graphics
from control import * # package for control theory calculations
from control.matlab import * # package for control theory calculations
ion() # display graphics automatically
```
## Time responses
- Step response
```python
sys = tf([2],[1,2,2]) # Define a system with transfer function C/R = 2/(s^2+2s+2)
Tv = arange(0,10,0.1) # Define simulation window between t=0 and t=10 with 0.1 increment
Cstep,_ = step(sys, T=Tv) # Compute step response
plot(Tv,Cstep) # Sketch the step response
```
- Step response (unstable system)
```python
sys2 = tf([2],[1,-2,2]) # Define a system with transfer function C/R = 2/(s^2-2s+2)
Cstep2,_ = step(sys2, T=Tv) # Compute step response
plot(Tv,Cstep2) # Sketch the step response
```
- For other types of input (ramp, parabola, sine waves,...), one needs to define explicitly the input data
```python
Rramp = Tv # Unit ramp input
Rparabola = [t*t for t in Tv] # Unit parabola input
Rsine = [sin(t) for t in Tv] # Sine input
_,Cramp,_  = forced_response(sys, T=Tv, U=Rramp) # Compute ramp response
_,Cparabola,_  = forced_response(sys, T=Tv, U=Rparabola) # Compute parabola response
_,Csine,_  = forced_response(sys, T=Tv, U=Rsine) # Compute sine response
plot(Tv,Rramp,Tv,Cramp) # Plot ramp response
plot(Tv,Rparabola,Tv,Cparabola) # Plot parabola response
plot(Tv,Rsine,Tv,Csine) # Plot sine response
```

## Polynomials
```python
D1 = poly1d([1,2,5]) # Define a polynomial D1 = s^2+2s+5 
D2 = poly1d([1,3,20]) # Define a polynomial D2 = s^2+3s+20
D = D1*D2 # Define a polynomial D = (s^2+2s+5)(s^2+3s+20)
N = poly1d([1,0.5]) # Define a polynomial N = s+0.5 
D.r # Find the roots of D
P = D*N.deriv()-N*D.deriv()
P.r # Find the roots of P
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
                                        # with gain K=0 to K=200 with 0.01 increment
bode(sys,logspace(-5,5,500),dB=True,deg=False) # Sketch the Bode plots of the open-loop system
                                        # for omega between 1e-5 and 1e5 and 500 sample points
```

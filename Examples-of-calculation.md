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
polyroots(P) # Find the roots of Q

```

## Root locus

## Bode plot

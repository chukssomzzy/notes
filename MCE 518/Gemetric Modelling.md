solid modelling is a geometry formed as a combination of constituent solid object Which are created mostly by sketching a two dimensional profile compose of line or curved entities and protruding the profile for a solid object, as the solid is being protruded the trace of the line or curved entities forms boundary surfaces that wraps with solid objects.

A fundamental knowledge of curves and surfaces which is also refer to as geometric modeling is needed before getting into solid modelling and CAD theory.A parametric represented of curve and surfaces aids to understand how the geometric model are defined mathematical.

==Geometric Modeling== is considered in general to be a branch of applied mathematics and computational geometry, that studies methods and algorithms for the mathematical description of shapes that represent geometry of objects.

> Understanding geometric modeling technique is a key step in learning CAD and understanding CAD behind the scene operations.

Once a solid background of geometric modeling is established it would be easy for you to learn how to use CAD, avoid potential problem and be able to diagnose problems encountered in solid models. To support creating model in a computer, computational algorithms must be implemented on the computer systems. 

## Parametric Curves 
CAD relies on parametric forms to describe curves and surfaces. In parametric forms of equations are presented in such a way X, Y, Z are decoupled and are subsequently represented. A good physical model for a parametric study is that of a moving particle. 
The parametric U represents time At any time u, the position of the particles is (x(u), y(u)). 

Two parts of a parametric curve may be identical even though the equation  
In general a planar 2D or spatial 3D curves can be represented in Parametric forms respectively as follows. 

![[IMG_20240311_101430_145.jpg]]

(equ1) Shows that the coordinate of the 
curves X, Y, Z are decoupled and represented independently by there respective functions (usually in explicit form). If u value is specified the coordinate of the curves can always be evaluated using (equ1). In (equ1) format the curve transformations can be easily taken care of by transforming the characteristics points of the curve of the point instead of the functions.

![[1710150135700.jpg]]

Deriving equation two in a formal way in a straight line, it's coordinate functions can be derived in a formal way with 

Where a1<sub>x</sub>

## Quadratic Curves

![[IMG_20240311_112348_648.jpg]]

Fig (2) 
Quadratic curve defined by a) There distinct points (spline curve), b) Two end points and a vector and c) Three control points (Bezier curve). 

Similar to Equ (4), a Quadratic curve is written in the following parametric forms.

![[IMG_20240311_105428_204.jpg]]

Rewriting Equ (11) in a matrix form, we have. 

![[IMG_20240311_110306_213.jpg]]

Therefore sum Equ(9), we have after substituting for A in (13)

![[IMG_20240311_112554_299.jpg]]

where N<sup>s</sup> = constant 3 x 3 matrix for any given Quadratic spline curve for which P1 is a + u = 1 / 2.
B<sup>s</sup> = 1 x 3 vector of the basis functions (also called blending functions), that is 



The superscript 's' represents spline can Eq (15) can be plotted. 
Therefore, Eq(14) can be re written as. 

![[IMG_20240311_111255_625.jpg]]

## Example 1 

![[IMG_20240311_112211_502.jpg]]

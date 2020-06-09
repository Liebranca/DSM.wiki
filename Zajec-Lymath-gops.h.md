# > lymath/gops.h

Library for general mathematical operations, done through templates. Most functions will accept any type, but obviously non-numeric values are virtually guaranteed to produce undefined behaviour. All parameters and return values are of type T unless where otherwise specified.

# 

>zjc::**max<T\>** (*v1, v2*)

Get maximum value in (v1, v2) and return it.

# 

>zjc::**min<T\>** (*v1, v2*)

Get minimum value in (v1, v2) and return it.

# 

>zjc::**submax<T\>** (*v1, v2*)

Substract maximum of (v1, v2) from minimum of (v1, v2) and return the result.

# 

>zjc::**submin<T\>** (*v1, v2*)

Substract minimum of (v1, v2) from maximum of (v1, v2) and return the result.

#

>zjc::**abs<T\>** (*v*)

Returns |v| or absolute value of v.

#

>zjc::**pow<T\>** (*v, e*)

Returns v to the eth power.

* **v** can be of any type T
* **e** must be an integer. Negative numbers return root.

# 

>zjc::**root<T\>**  (*v, e*)

Babylonian *approximate* of the eth root.

* **v** can be of any type T
* **e** must be an integer; root is calculated through 1/e

Return type is limited to float.

# 

>zjc::**approa<T\>** (*v1, v2, m*)

Return TRUE if v1 is within the range (v2-m, v2+m), else return FALSE.

#

>zjc::**approad<T\>** (*v1, v2, m*)

Returns DISTANCE, ie submin of (v1, v2) if v1 is within the range (v2-m, v2+m), else return 999

#

>zjc::**clamp<T\>** (*v, min, max*)

Clamp v to be in range (min, max)

#

>zjc::**ilerp<T\>** (*i1, i2, p, l*)

BROKEN AS INTENDED!

#

>zjc::**absclamp** (*v, min, max*)

Clamp |v| to range (min, max) and return v*sign

#

>zjc::**unipolar** (*v1, v2*)

Inverts v1 if it's sign is different from v2

#

>zjc::**codist** (x1, x2)

BROKEN AS INTENDED

# 

>class zjc::vRange<T, N>

Generates a dynamic array of T values which are successive multiples of N step.
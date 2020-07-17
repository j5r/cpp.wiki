# Class Matrix (file matrix.cpp)

This library is currently being created. Take a look at the [progress](https://github.com/j5r/cpp/projects/1?fullscreen=true).

## Model

Here I put  the model of the class **Matrix**.

`Template: <T>`

Attributes | Type | 
-----------| ---- | 
nrows | int | 
ncols | int |
myself | **T |
isdestroyed | bool | 






## Dynamic Methods: an overview

The following table summarizes the dynamic methods of the class **Matrix**. I will describe them better in another page.
The methods that starts with an underscore "`_`" changes the matrix itself. So, be carefull at using them. An exception is the method
`set(i,j,v)` that also changes the matrix. The other methods do not affect the matrix, but return a copy.


Dynamic Methods | Short description | Signature 1 | Signature 2 
----------------|:------------------|:------------|:-------------
_add | Add a matrix/scalar to itself | **m**: Matrix | **s**: int,float,double
_sub | Subtract a matrix/scalar to itself | **m**: Matrix | **s**: int,float,double
_smult | Scale itself by a scalar value | **s**: int,float,double
_sdiv | Divides itself by a scalar value| **s**: int,float,double
_zeros | Fills itself with zero | _**void**_
_eye | Fills itself with zero, and ones on the main diagonal | _**void**_
_ones | Fills itself with ones | _**void**_
print | Prints the first and last 3 columns and rows | _**void**_
printfull | Prints all entries of the matrix | _**void**_
printrows | Prints the specified rows | **start,end,step=1**: int
printcols | Prints the specified columns |**start,end,step=1**: int
get | Gets the specified entry | **i,j**: int
set | Sets the specified entry with a given value | **i,j**: int ~ **v**: int,float,double
operator+ | Returns the sum within a copy | **m**: Matrix | **s**: int,float,double
operator- | Returns the diference within a copy | **m**: Matrix | **s**: int,float,double
operator* | Returns the (dot) product within a copy | **m**: Matrix | **s**: int,float,double
operator/ | Returns the division by scalar within a copy | **s**: int,float,double
concatrows | Returns a copy with some rows concatenated at the end | **m**: Matrix
concatcols | Returns a copy with some columns concatenated at the end | **m**: Matrix
_copy | Copies a matrix to itself | **m**: Matrix
copy | Returns a copy | _**void**_
diag | Retunrs the diagonal into a matrix | **d=0**: int
transpose | Returns the transposed matrix | _**void**_
_load | Loads the matrix from a file | **fn**: string
_save | Saves the matrix into a file | **fn**: string
inverse | Returns the inverse | _**void**_
part1.py readme

Running the file will compute the Paschal matrices part of the program. Note that there is also a second version of part1.py included, called part1_plot.py that plots the paschal matrices using a plotting plugin. This is just included as a reference.



Overview:

To call any function in the file, run a standard python command for running methods in terminal, like the following:

python -c 'from part1 import *; print solve_givens_b("testaug.dat")'

Note that .dat files should be passed in as strings. These methods also work if you edit the python file itself and pass in initialized numpy matrices in the following form:

my_augmented_matrix = np.matrix([
	[1, 2, 3, 1],
	[4, 5, 6, 2],
	[7, 8, 9, 3]
])
print solve_givens_b(my_augmented_matrix)



How to run methods:

lu_fact
Params: (A matrix)
This function will return L, U, and the error in an array.

qr_fact_househ and qr_fact_givens
Params: (A matrix)
Call the function in command line with a .dat file or modify the code, passing in a numpy matrix. It will return Q, R, and the error in an array.

solve_qr_b
Params: ([A|b] matrix, function)
This function can be run by passing in a matrix as the first parameter, and either of the functions qr_fact_givens or qr_fact_househ as the second parameter to choose which QR to do. For simplicity, this function has been broken down into two functions that don?t require the second parameter (see below).

solve_househ_b and solve_givens_b
Params: ([A|b] matrix)
Returns the xSolution, Ax - b error, and QR ? A error.

solve_lu_b
Params: ([A|b] matrix)
This function will return the xSolution, the Ax ? b error, and the LU ? a error.

solve_b
Params: (A matrix, B matrix)
This function is used in the background to solve systems of equations.

Other functions for background processes: 
form_paschal_matrix, form_b_matrix, solve_paschal.





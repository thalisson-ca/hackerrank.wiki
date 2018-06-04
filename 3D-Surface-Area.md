# Links
* Problem Description: https://www.hackerrank.com/challenges/3d-surface-area/problem
* Code: https://github.com/thalisson-ca/hackerrank/blob/master/Core%20CS/Algorithms/Implementation/3d-surface-area.cs

# How I resolved
It is a simple math problem. You will use a variable to keep the track for the surface area. For each value in matrix, you will check the following rules:
* If the value is more than 0, add 2 to the total area for the top and bottom side;
* If the current position is a top border (i=0), add the value to the total area, if it is not, add the absolute value of the difference between the current value and the previous 'i' position ([i-1][j]);
* If the current position is a bottom border (i=A.Lenght-1), add the value to the total area;
* If the current position is a left border (j=0), add the value to the total area, if it is not, add the absolute value of the difference between the current value and the previous 'j' position ([i][j-1]);
* If the current position is a rigth border (j=A[i].Lenght-1), add the value to the total area;

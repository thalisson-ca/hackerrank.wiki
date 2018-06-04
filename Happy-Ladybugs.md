# Links
* Problem Description: https://www.hackerrank.com/challenges/happy-ladybugs/problem
* Code: https://github.com/thalisson-ca/hackerrank/blob/master/Core%20CS/Algorithms/Implementation/happy-ladybugs.cs

# How I resolved
This is a game where the initial conditions determines the results. By the rules, there are three situations that influence the result:
1. Each ladybug color must have at least 2 ladybugs (A), because if there is only 1, this ladybug will never be happy :(
2. If all ladybugs are happy (B) since the beggining, it is an automatic "YES";
3. If condition 1 is met, but not 2, the game must have at least one free space (C) to move the ladybug. That's because if there isn't a free space, you cannot move the ladybug to make her happy, so it is a "NO";

To determine condition 1, I have created a dictionary to mark if there is more than one ladybug. The key is the color, if it is the first ladybug. If this already exists, this means that it is at least, a second ladybug, so there is a possibility to make this color happy.

To determine condition 2, I check if the current ladybug is the same color that the previous. If it is not the same twice in a row, so there is a ladybug that is not happy.

And finally, to check the condition 3, I need to check if there is an empty space. Just check if the current character is "_".
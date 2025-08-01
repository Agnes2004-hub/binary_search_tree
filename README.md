This is a C++ group assignment that titled in Binary Tree Search, I combine the codes and test the whole program and find out the logical error. I take the part in

(a) Write a function bool readFile(const char *filename, BST *t1) in main that reads student records from a text file and stores them according 
to the student id in a binary search tree (BST). The function prints to screen the number of student records successfully read. 
The function return false if file not successfully open and true otherwise. Refer to sample input text file student.txt given. 
An example of a student record BST is shown in Figure 3.1. Its data in the text file format, student.txt is included in the sample textfile folder. 
In the tree, each node stores a student record. The key for the BST is the id of each student.

(c)	Write a function bool BST::display(int order, int source) in BST class that traverses a BST tree recursively and print the content of every node 
(Note: You need to print all information for each student such as name, id, address, DOB, phone number, course and cgpa). 
The order variable is to specify if user want to print in ascending or descending order according to id. 
Use order = 1 for ascending and order = 2 for descending.
The source variable is used to specify where to print the output. 
Use source = 1 to print to screen and source = 2 to print to a file name “student-info.txt”. 
Function will return false for empty tree and true otherwise. 

Singly Linked List – Insert at Beginning (C Program)

This project demonstrates how to implement a Singly Linked List in C and perform insertion at the beginning of the list.

🧾 Program Description

The program:

Defines a Node structure with:

data (integer value)

next pointer

Implements a function to insert a new node at the beginning of the linked list.

Implements a function to print the linked list.

Inserts three nodes and displays the final list.

🧠 Concepts Used

Structures in C

Pointers and pointer to pointer (struct Node**)

Dynamic memory allocation using malloc()

Linked List operations

Function implementation

Traversal using while loop

🔄 How Insertion at Beginning Works

Create a new node using malloc().

Assign the data to the new node.

Set the new node’s next pointer to the current head.

Update the head pointer to the new node.

This ensures the new node becomes the first node in the list.

🖨 Output Format

Nodes are printed in the following format:

30 -> 20 -> 10 -> NULL

Since insertion is done at the beginning, the order is reversed from insertion order.

🚀 How to Run
🔹 Compile the Program
gcc main.c -o output
🔹 Run the Program
./output

(For Windows)

output.exe
📂 Project Structure
📁 linked-list-insert-beginning
 ├── main.c
 └── README.md
🔧 Possible Improvements

Add insertion at end

Add deletion operation

Take user input dynamically

Free allocated memory using free()

Implement menu-driven program

📊 Sample Output
30 -> 20 -> 10 -> NULL
👨‍💻 Author


⭐ Menu-driven linked list version

⭐ Complete linked list implementation (insert, delete, search)

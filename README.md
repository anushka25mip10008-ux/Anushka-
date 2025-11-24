
STATIONARY MANAGEMENT APPLICATION README

This is a simple Stationary Management application developed using Python's Tkinter library. It serves as a basic billing system for a stationary shop, allowing users to input the quantity of various items and calculate the total bill.


Features

GUI Interface: A graphical user interface built with Tkinter for user interaction.
Main Menu: Displays the list of available stationary items along with their unit prices.
Quantity Input: Dedicated entry boxes for users to input the quantity of each stationary item.
Total Calculation: Calculates the total cost based on the quantity and unit price of selected items.
Reset Functionality: Clears all quantity inputs and the total bill.
Bill Display: Shows the calculated total bill.


Prerequisites

To run this application, you need to have Python installed on your system.
The application uses the built-in Tkinter library, which is typically included with standard Python installations.


Getting Started

Save the Code: Save the provided Python code into a file named STATIONARY_MANAGEMENT_final.py (or any other name ending with .py).
Run the Application: Open your terminal or command prompt, navigate to the directory where you saved the file, and execute the script using the following command: Bash     python STATIONARY_MANAGEMENT_final.py
    
Use the Interface:
The Main Menu frame on the left shows the item name and its price (e.g., pencil.......5/-).
The middle frame contains entry boxes corresponding to each item. Enter the quantity of the item you wish to purchase in the respective entry box. Leave the box empty or put '0' if the item is not purchased.
Click the total button to calculate the total bill. The result will be displayed in the Bill frame on the right.
Click the reset button to clear all inputs and the bill amount.


Key Code Components


1. Tkinter Setup

Initializes the main window and sets its dimensions and title.
Python



root=Tk()
root.geometry("1200x600")
root.title("stationary managnment")
root.resizable(False,False)

2. Reset() Function

Clears the content of all quantity entry boxes and the total_bill display.
Python



def Reset():
    # ... deletes content from all entry fields and resets total_bill
    total_bill.set("")

3. Total() Function

This is the core calculation logic:
It attempts to convert the quantity (StringVar) of each item to an integer, defaulting to 0 if the input is empty or invalid (error handling using try-except).
It calculates the cost of each item by multiplying the quantity by its predefined unit price.
Unit Prices: Pencil (5), Eraser (3), Pen (5), Ruler (10), Sharpner (5), Pencil Box (50), Paint Colours (50), Whitner (30), Sketch Pen (20).
It sums up all individual costs to get the totalcost and updates the total_bill label on the bill frame.
Python



def Total():
    # ... logic for getting quantities (a1 to a9)
    # ... defines costs (c1 to c9)
    # define cost per item
    c1=5*a1
    # ...
    totalcost=c1+c2+c3+c4+c5+c6+c7+c8+c9
    total_bill.set(f"Rs. {totalcost}")

4. Interface Elements

Frames: f (Main Menu), f1 (Entry/Buttons), f2 (Bill Display) are used to organize the layout.
Variables: StringVar objects (e.g., pencil, eraser) are used to hold the quantity input from the entry boxes.
Widgets: Labels for displaying item names and prices, Entry widgets for quantity input, and Button widgets for the Total and Reset commands.


Planned Improvements (Future Work)

Database Integration: Store item prices and transaction history in a file or database.
Bill Generation: Implement a feature to generate and save a detailed receipt.
Input Validation: Add more robust validation to ensure only positive integer inputs are accepted for quantity.
Dynamic Pricing: Allow shop owner to easily change the unit prices without modifying the code.

***Resource Tracker Application Documentation.***
**Introduction.**
The Resource Tracker application is a graphical user interface (GUI) tool designed to help manage resources, roles, and costs within a project or organization. Built using the tkinter library in Python, this application allows users to define roles, track quantities of each role, calculate blended rates, edit pay rates, set discounts, and calculate total costs based on hours worked.

**Classes.**
Role
A simple class that defines a role with a name and a rate per hour.

**ResourceTracker**
This class serves as the core of the application. It manages roles, their quantities, and calculations related to blended rates, total costs, editing pay rates, and setting discounts.

**ResourceTrackerApp Class**
This class extends tk.Tk to create the main application window. It initializes the application, creates GUI components, and defines their functionality.

**Creating Widgets and GUI Layout**
The create_widgets method creates and places GUI components in a grid layout using the grid method. Widgets include labels, buttons, and entry fields.

**Functionality of GUI Components**
Adding New Role: Users can add a new role with a name and a rate per hour. Data is entered through entry fields, and clicking the "Add New Role" button adds the role to the ResourceTracker instance.

**Adding Existing Role:** Users can select an existing role from the available roles list and specify the quantity. Clicking the "Add Role" button adds the role with the specified quantity to the tracker.

**Deleting Role:** 
Users can select a role from the available roles list and delete it from the list and the tracker.

**Calculating Blended Rate:** 
Clicking the "Calculate Blended Rate" button calculates and displays the blended billable rate for selected roles.

**Editing Pay:** 
Users can edit the pay rate for an existing role. The updated rate reflects in the available roles list and the tracker.

**Setting Discount:** 
Users can set a discount percentage that affects the blended billable rate.

**Calculating Total Cost:** Users can enter the number of weeks and hours per week, and the "Calculate Total Cost" button calculates and displays the total cost based on the blended rate and entered hours.

**Restarting the Application**
The restart method resets the ResourceTracker instance and clears input fields, allowing users to start over.

**Getting Started**
Install Python and the tkinter library if not already installed.
Clone the repository and navigate to the application directory.
Run the application using the command python resource_tracker.py.
Interact with the GUI components to manage roles, calculate rates, and track costs.
Usage:
Add new roles with rates per hour using the "Add New Role" section.
Add existing roles and quantities in the "Add Role" section.
Delete roles from the available roles list and tracker using the "Delete Role" button.
Calculate the blended billable rate by clicking "Calculate Blended Rate."
Edit pay rates and update them for roles using the "Edit Pay" section.
Set a discount percentage to adjust the blended rate using the "Set Discount" section.
Calculate total costs based on entered weeks and hours using the "Calculate Total Cost" section.
Notes:
Ensure input values are correctly formatted to avoid errors.
Use the "Reset and Start Over" button to restart the application and clear data.
Conclusion
The Resource Tracker application demonstrates the creation of a GUI tool for managing resources, roles, and costs. Its features allow efficient resource tracking, rate calculations, and cost estimations for project management or organizational purposes.
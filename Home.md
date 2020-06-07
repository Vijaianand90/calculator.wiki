# Use Case
Calculator

![](https://user-images.githubusercontent.com/63360515/83750918-a48f4200-a683-11ea-95a7-5616f9c502ec.png)


You probably already know how these work. Add, subtract, multiply, divide… Clicking the numbers or the operations should perform the action.

For added challenge, respond to keyboard input too. You shouldn’t need to add an <input> element to make this work. If you do use an <input>, make it so that the user doesn’t need to focus the input control to type into it.

Spend a little time thinking about how the state will be represented. Do you need to store more than just the numbers on the display? When you type a new number, does it replace the display with that number, or append it to the end?

# Approach
## Calculator Component Tree
![Calculator](https://user-images.githubusercontent.com/63360515/83751423-752d0500-a684-11ea-921d-dd74f091f4e0.png)
### Dump Components
#### Control
This component will have all controls for user interaction.we will not have any business logic in this component. Any user action performed will be replicated to Smart Component by means of Reference props functions.
On the Single source of truth rule basis we are not maintaining any state in this component.In other words, it will simply notifies the smart component in case of any actions.

#### Resultpane
This component only displays the result of calculations entered by end user.

#### Summary
This component displays the summary of expressions entered by end user

### Smart Components
#### App
This component will be the root or core component. Calculator program business logic goes here. It is state-full component where it handles states of all dump components.It handles the callback functions of dump components.

# How to handle user actions from dump control component?
* We will have action handlers functions for every handler in App component and its reference will passed via props to control component
* On click on any control will have reference function which is by default referring to the function handler in app component.

# Calculation Logic
* The actions from the user will be converted to expression with high order precedence and low order precedence.
* The converted expression will be passed to **eval** function and finally we will get the summary result to display

# How to handle keyboard inputs from the user?
## React Life Cycle Mounting Phase
### ComponentDidMount
* This event will be triggered in the mounting phase of the component once it is rendered.
* Once DOM element is rendered, then we will attach the event Listener to the **KeyPress **event
* Now get the key from keypress event and Map the corresponding event handler based on the Key already we done for Click actions
 
# Output

![Calc_Output](https://user-images.githubusercontent.com/63360515/83967199-039bc380-a8dd-11ea-8950-275e53fa68d1.png)
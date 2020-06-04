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
This component will have all controls for user interaction.we will not have any business logic in this component. Any user action performed will be replicated to Smart Component by means of Reference props.

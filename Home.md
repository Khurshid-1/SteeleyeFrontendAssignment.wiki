# 1. Explain what the simple List component does.

Answer:- We have an array of strings named Items and in this suppose there are 6 elements. **[ “Rahul”, “Ankit”,”Sujan”,”Kishan”,”Sankalp”]**
 So, It will maps **WrappedSingleListItem Component** six times and it will create a unordered list of 6 list item items.
And for each list element we will pass an object as a props and in this object we have 4 elememts.
**Index, IsSelected, OnClicckHandler, Text**. And based on the value of bool isSelected is whether true or false it will change the background color of list items.

In initially, when we add the elements in items array it will change the value of selected index as null (which is false). That will make the background color of list item to the red.

Now when we click on any list item it will call the fuction **onClickHandler** and pass its item  index and pass its item index as an arguments. Now this, onClickHandler function will pass as a props to **WrappedSingleListItem**. And,  this function will called the **handledClick** function which will change the value of selected index to items index and also will change the background color of all the list items to **green**. 

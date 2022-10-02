# 1. Explain what the simple List component does?

 ** Answer**:- We have an array of strings named Items and in this suppose there are 6 elements. **[ “Rahul”, “Ankit”,”Sujan”,”Kishan”,”Sankalp”]**
 So, It will maps **WrappedSingleListItem Component** six times and it will create a unordered list of 6 list item items.
And for each list element we will pass an object as a props and in this object we have 4 elememts.
 **Index, IsSelected, OnClicckHandler, Text**. And based on the value of bool isSelected is whether true or false it will change the background color of list items.
   In initially, when we add the elements in items array it will change the value of selected index as null (which is false). That will make the background color of list item to the red.
   Now when we click on any list item it will call the fuction **onClickHandler** and pass its item  index and pass its item index as an arguments. Now this, onClickHandler function will pass as a props to **WrappedSingleListItem**. And,  this function will called the **handledClick** function which will change the value of selected index to items index and also will change the background color of all the list items to **green**.
 
## (Whenever we add new item in items array selected index’s value will changed to null and background color of all list item will change to red.)
<img width="143" alt="1" src="https://user-images.githubusercontent.com/70855810/193450653-46107f10-0461-43f7-8566-cd74723eacb6.png">


## (When we click on any of the list item it will change the selectedItem’s index  value to the items index value and change the background colour of the all list elements to green )
<img width="130" alt="green" src="https://user-images.githubusercontent.com/70855810/193450743-b215ae24-330c-426d-a97c-9c5db64ce798.png">



## (Wherever we add a new item in array it will change back the background color of all the list item to red)
<img width="143" alt="1" src="https://user-images.githubusercontent.com/70855810/193450924-bfcb6dfc-1d62-431f-9841-3447de2208d4.png">


# 2.What problems / warnings are there with code?

### 1) 
`import PropTypes from 'prop-types'; `

Props type is use for validation is we pass the wrong value then it us give us a warning.

`WrappedSingleListItem.propTypes = {`

  `index: PropTypes.number,`

  `isSelected: PropTypes.bool,`

  `onClickHandler: PropTypes.func.isRequired,`

  `text: PropTypes.string.isRequired,`

`};`

For example , in index we can only pass numbers, in isSelected we can only pass boll values , in onClickHandler we can only pass function., in text we can proved only string values. 
If we try to provide any other value instead of these  then it will give us a warning and wherever isRequied is used then it will necessary to pass those value otherwise this will also give us an warning.

### 2)

When we click on any item it will change the background colour of all the items instead of only change the background colour  of the selected item.

<img width="122" alt="changedcolour" src="https://user-images.githubusercontent.com/70855810/193451321-ef1ce071-f971-4baf-aa17-8b6f0f80fde0.png">
 


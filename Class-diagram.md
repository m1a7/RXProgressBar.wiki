<br>
<br>

[Watch scheme on full screen](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/FinalDiagram-Full-Resolution.png)
![](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/FinalDiagram-Full-Resolution.png)

# Table of Contents
- [General](#general)
- [Protocol-Layer](#Protocol-Layer)
- [Parent-Objects-Layer](#Parent-Objects-Layer)
- [Child-Objects-Layer](#Child-Objects-Layer)

<br>
=====================================================================
<br>


### General <br>


<br>
=====================================================================
<br>



### Protocol-Layer <br>

"Protocol Layer" -  Contains several protocols. In the future we'll provide them everywhere. That would not write the arguments to the exact class names.

[Read more about Protocol-Layer](https://github.com/m1a7/RXProgressBar/wiki/Protocols-Layer)


| Protocols | Description |
| --- | --- |
|  RXBaseCellProtocol     |This Protocol implements all cells RXProgressBar       |
|  RXBaseViewModelCellProtocol    | This Protocol is implemented by all RXProgressbar's ViewModel      |
|  RXBaseCellModelProtocol    |     This Protocol is implemented by all RXProgressBar's model cells   |
<br>

<br>
=====================================================================
<br>


### Parent-Objects-Layer <br>

"Parent Objects Layer" -Here provided with the basic objects for cells/viewmodel/models. Which will be the inheritance. They implement the most basic methods and properties.

<br>[Read more about Parent Objects Layer](https://github.com/m1a7/RXProgressBar/wiki/Parent-Objects-Layer)

| Methods or Properties | Description |
| --- | --- |
| RXBaseCell : UITableViewCell < RXBaseCellProtocol >      | Basic class for RXBeginCell/RXMiddleCell/RXEndCell.    |
| RXBaseViewModelCell: NSObject < RXBaseViewModelCellProtocol>     | Basic class for  RXBeginViewModelCell/RXMiddleViewModelCell/RXEndViewModelCell. Has reference on RXProgressBar, remove methods, check cell's status, height and width properties under which calculations were made. etc.    |
| RXBaseCellModel: NSObject < RXBaseCellModelProtocol >     |Basic class for RXBeginCellModel/RXMiddleCellModel/RXEndCellModel. No data is currently stored. But this is done for the future... |


<br>
=====================================================================
<br>

### Child-Objects-Layer

"Child Objects Layer" - Objects are implemented here
(Cell/ViewModel/Model) all three directions. For Begin/Middle/End level.

<br>[Read more about Child-Objects-Layer](https://github.com/m1a7/RXProgressBar/wiki/Child-Objects-Layer)

| Objects | Description |
| --- | --- |
|   RXBeginCell     |    ![alt text](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/ImagesForWiki/RXBeginCell-Desc.png) |
|  RXBeginViewModelCell    |     ViewModel for RXBeginCell   |
|  RXBeginCellModel    |     Model for   RXBeginCell  |
|  RXMiddleCell    |    ![alt text](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/ImagesForWiki/RXMiddleCell-Desc.png)     |
|  RXMiddleViewModelCell     |    ViewModel for RXMiddleCell    |
|  RXMiddleCellModel   |    Model for   RXMiddleCell       |
|  RXEndCell    |    ![alt text](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/ImagesForWiki/RXEndCell-Desc.png)     |
|  RXEndViewModelCell     |    ViewModel for RXEndCell    |
|  RXEndCellModel   |    Model for   RXEndCell       |

<br>
=====================================================================
<br>
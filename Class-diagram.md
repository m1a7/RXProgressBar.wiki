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

"Protocol Layer" -  Содержит в себе несколько протоколов. В дальнейшем мы будем указывать их везде. Что бы не писать в аргументах точные имена классов. 

[Читать подробнее о Protocol-Layer](https://github.com/m1a7/RXProgressBar/wiki/Protocols-Layer)


| Protocols | Description |
| --- | --- |
|  RXBaseCellProtocol     | Данный протокол реализуют все ячейки RXProgressBar       |
|  RXBaseViewModelCellProtocol    | Данный протокол реализуют все ViewModel RXProgressbar       |
|  RXBaseCellModelProtocol    |     Данный протокол реализуют все модели ячеек  RXProgressBar  |
<br>

<br>
=====================================================================
<br>


### Parent-Objects-Layer <br>

"Parent Objects Layer" - Здесь реализованы базовые объекты для ячеек/viewmodel/моделей. От которых будет происходить наследование. В них реализованы самые основные методы и свойства.

<br>[Читать подробнее о Parent Objects Layer](https://github.com/m1a7/RXProgressBar/wiki/Parent-Objects-Layer)

| Methods or Properties | Description |
| --- | --- |
| RXBaseCell : UITableViewCell < RXBaseCellProtocol >      |   Базовый класс для RXBeginCell/RXMiddleCell/RXEndCell.    |
| RXBaseViewModelCell: NSObject < RXBaseViewModelCellProtocol>     |     Базовый класс для  RXBeginViewModelCell/RXMiddleViewModelCell/RXEndViewModelCell. Содержит ссылки на RXProgressBar, методы удаления, проверки статуса ячейки, свойства высоты и ширины под которые были сделаны расчеты. и т.Д.    |
| RXBaseCellModel: NSObject < RXBaseCellModelProtocol >     |  Базовый класс для RXBeginCellModel/RXMiddleCellModel/RXEndCellModel. В данный момент не хранят никаких данных. Но это сделано на будущие..      |


<br>
=====================================================================
<br>

### Child-Objects-Layer

"Child Objects Layer" - Тут реализованы объекты (Cell/ViewModel/Model) всех трех направлений. Для Begin/Middle/End уровня.

<br>[Читать подробнее о Child-Objects-Layer](https://github.com/m1a7/RXProgressBar/wiki/Child-Objects-Layer)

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
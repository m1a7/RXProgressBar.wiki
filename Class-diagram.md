[Watch scheme on full screen](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/FinalDiagram-Full-Resolution.png)
![](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/FinalDiagram-Full-Resolution.png)

# Table of Contents
- [General](#general)
- [RXBaseCellProtocol](#RXBaseCellProtocol)
- [RXBaseViewModelCellProtocol](#RXBaseViewModelCellProtocol)
- [RXBaseCellModelProtocol](#RXBaseCellModelProtocol)


### General <br>
"Protocol Layer" -  Содержит в себе несколько протоколов

- RXBaseCellProtocol 	       <NSObject>
- RXBaseViewModelCellProtocol  <NSObject>
- RXBaseCellModelProtocol      <NSObject>

<br>
<br>

***

### RXBaseCellProtocol

```objectivec
@protocol RXBaseCellProtocol <NSObject>

@property(strong,nonatomic) RXCheckPoint* checkPoint;
@property(strong,nonatomic) RXBeforeLine* lineBeforePoint;
@property(strong,nonatomic) RXAfterLine*  lineAfterPoint;

- (void) initVerticalLineAndCheckPoint:(id<RXBaseViewModelCellProtocol>)vm 
                     andFrameSuperView:(CGRect)frame 
                       andIndexInArray:(NSInteger) index;

+ (CGFloat) calculateHeightByUIConfig:(RXUIConfig*) config
                               withVM:(id<RXBaseViewModelCellProtocol>) vm 
                   withSuperViewWidth:(CGFloat)width;
@end
```

Протокол был создан для ячеек:<br>         

|              |    RXBaseCell : UITableviewCell <RXBaseCellProtocol>  |            |
| :---         |     :---:      |          ---: |
| RXBeginCell: RXBaseCell  | RXMiddleCell: RXBaseCell   | RXEndCell: RXBaseCell     |

### Описание свойств


| Methods or Properties | Description |
| --- | --- |
|   RXCheckPoint* checkPoint       |    это тот самый круг с картинки. Этот объект является наследником UILabel. Поэтому он может отображать текст.В стандартной реализации следующие стили вставляют текст в (checkPoint). А точнее порядковый номер каждой инструкции:<br>RXProgressBarStyle3<br>RXProgressBarStyle4<br> <br> Также (checkPoint) поддерживает два варианта закругления (полная окружность, и легко закругленный квадрат), за это отвечает свойство RXRoundDegree roundType. <br> ![](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/ImagesForWiki/RXCheckPoint-Desc.png)|
|     RXBeforeLine* lineBeforePoint<br><br>RXAfterLine*  lineAfterPoint<br>  |   Эти свойства отвечают за вертикальные линии над окружностью (checkPoint) и после нее. Каждый из объектов lineBeforePoint и lineAfterPoint возможно кастомизировать, задать отступы, цвет и т.д. <br> ![ ](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/ImagesForWiki/RXBeforeLine-Desc.png)      |
|   - (void) initVerticalLineAndCheckPoint:(id<RXBaseViewModelCellProtocol>)vm <br>andFrameSuperView:(CGRect)frame <br>andIndexInArray:(NSInteger) index;   |   Рисует вертикальные линии(рассчитывает координаты для них, задает цветовые схемы относительно статуса ячейки)     |
|   + (CGFloat) calculateHeightByUIConfig:(RXUIConfig*) config  withVM:(id<RXBaseViewModelCellProtocol>) vm  withSuperViewWidth:(CGFloat)width;   |    Метод должен расчитывать высоту. Каждая ячейка сама выполняет реализацию.     |



***


<br>

### RXBaseViewModelCellProtocol

Протокол для ViewModel ячеек.

```objectivec
typedef enum  RXStatusCell {
    RXStatusCellIsDone,
    RXStatusCellIsInProcess,
    RXStatusCellIsInWaiting
} RXStatusCell;

@protocol RXBaseViewModelCellProtocol <NSObject>

@property (weak,   nonatomic) RXProgressBar* progressBar;
@property (assign, nonatomic) RXStatusCell cellStatus;

 - (void)  deleteRow;
 - (void)  deleteAllRowsAtProgressBar;
 - (float) getTotalHeightWithOffset:(float) offset; 

- (BOOL) statusCellIsDone;
- (BOOL) statusCellInProcess;
- (BOOL) statusCellIsWaiting;

@end
```

Данные ячейки поддерживают этот протокол

|              |    RXBaseViewModelCell : NSObject < RXBaseViewModelCellProtocol >  |            |
| :---         |     :---:      |          ---: |
| RXBeginViewModelCell : RXBaseViewModelCell  | RXMiddleViewModelCell : RXBaseViewModelCell   | RXEndViewModelCell : RXBaseViewModelCell     |

#### Описание свойств:
 
| Methods or Properties | Description |
| --- | --- |
| typedef enum  RXStatusCell { <br>  RXStatusCellIsDone,<br>   RXStatusCellIsInProcess,<br>   RXStatusCellIsInWaiting<br>} RXStatusCell; |  -  RXStatusCellIsDone, - говорит о том что ячейка "уже прочитана"<br>-  RXStatusCellIsInProcess, - говорит о том что ячейка находиться в процессе "чтения"<br>-  RXStatusCellIsInWaiting  - говорит о том что ячейка ожидает "чтения" |
| RXProgressBar* progressBar | Слабая ссылка на RXProgressBar. Это нужно чтобы в будущем можно было обратиться к другим объектам. |
| RXStatusCell cellStatus | тут храниться статус ячейки. |
| - (void)  deleteRow; | Удаление одной ячейки |
| - (void)  deleteAllRowsAtProgressBar;  | Удаление всех ячеек из этого RXProgressBar |
| - (float) getTotalHeightWithOffset:(float) offset; |  Расчеты высоты вместе с отступами между UI компонентами|

<br> 
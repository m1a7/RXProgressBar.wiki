[Watch scheme on full screen](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/FinalDiagram-Full-Resolution.png)
![](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/FinalDiagram-Full-Resolution.png)

# Table of Contents
- [General](#general)
- [RXBaseCellProtocol](#RXBaseCellProtocol)
- [RXBaseViewModelCellProtocol](#RXBaseViewModelCellProtocol)
- [RXBaseCellModelProtocol](#RXBaseCellModelProtocol)


### General <br>
"Protocol Layer" - It contains several protocols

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

A Protocol was created for the cells:<br>         

|              |    RXBaseCell : UITableviewCell <RXBaseCellProtocol>  |            |
| :---         |     :---:      |          ---: |
| RXBeginCell: RXBaseCell  | RXMiddleCell: RXBaseCell   | RXEndCell: RXBaseCell     |

### Description of the properties


| Methods or Properties | Description |
| --- | --- |
|   RXCheckPoint* checkPoint       |    This is the circle from the picture.This object is the heir of the UILabel. Therefore, it can display text. In the standard implementation, the following styles insert text into (checkPoint).Or rather, the sequence number of each instruction:<br>RXProgressBarStyle3<br>RXProgressBarStyle4<br> <br> Also (checkPoint) supports two methods of rounding (full circle, and easily rounded square), the property is responsible for this RXRoundDegree roundType. <br> ![](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/ImagesForWiki/RXCheckPoint-Desc.png)|
|     RXBeforeLine* lineBeforePoint<br><br>RXAfterLine*  lineAfterPoint<br>  |   These properties are responsible for the vertical lines above the circle (checkPoint)and after it. Each of the objectslineBeforePoint и lineAfterPoint it is possible to customize, set indents, color, etc. <br> ![ ](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/ImagesForWiki/RXBeforeLine-Desc.png)      |
|   - (void) initVerticalLineAndCheckPoint:(id<RXBaseViewModelCellProtocol>)vm <br>andFrameSuperView:(CGRect)frame <br>andIndexInArray:(NSInteger) index;   |   Draws a vertical line(calculates the coordinates for them, sets a color scheme regarding the status of the cell)     |
|   + (CGFloat) calculateHeightByUIConfig:(RXUIConfig*) config  withVM:(id<RXBaseViewModelCellProtocol>) vm  withSuperViewWidth:(CGFloat)width;   |   The method should calculate the height. Each cell itself executes the implementation.    |



***


<br>

### RXBaseViewModelCellProtocol

Protocol ViewModel's cell.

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

These cells support this Protocol

|              |    RXBaseViewModelCell : NSObject < RXBaseViewModelCellProtocol >  |            |
| :---         |     :---:      |          ---: |
| RXBeginViewModelCell : RXBaseViewModelCell  | RXMiddleViewModelCell : RXBaseViewModelCell   | RXEndViewModelCell : RXBaseViewModelCell     |

#### Description of the properties:
 
| Methods or Properties | Description |
| --- | --- |
| typedef enum  RXStatusCell { <br>  RXStatusCellIsDone,<br>   RXStatusCellIsInProcess,<br>   RXStatusCellIsInWaiting<br>} RXStatusCell; |  -  RXStatusCellIsDone, - says that the cell is "already read"<br>-  RXStatusCellIsInProcess, - indicates that the cell is in the process of " reading"<br>-  RXStatusCellIsInWaiting  - indicates that the cell is waiting for a " read" || RXProgressBar* progressBar |The weak link on RXProgressBar. This is necessary in order to be able to refer to other objects in the future. |
| RXStatusCell cellStatus | here to store the status of the cell. |
| - (void)  deleteRow; | Deleting a single cell |
| - (void)  deleteAllRowsAtProgressBar;  |Remove all cells from this RXProgressBar |
| - (float) getTotalHeightWithOffset:(float) offset; | Calculations of the height along with the spacing between UI components|

<br> 
[Watch scheme on full screen](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/FinalDiagram-Full-Resolution.png)
![](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/FinalDiagram-Full-Resolution.png)

# General

"Protocol Layer" -  Содержит в себе несколько протоколов

- RXBaseCellProtocol 	       <NSObject>
- RXBaseViewModelCellProtocol  <NSObject>
- RXBaseCellModelProtocol      <NSObject>

<br>
<br>


# Table of Contents
- [General](#general)
- [RXBaseCellProtocol](#RXBaseCellProtocol)
- [RXBaseViewModelCellProtocol](#RXBaseViewModelCellProtocol)
- [RXBaseCellModelProtocol](#RXBaseCellModelProtocol)

___


## RXBaseCellProtocol

Протокол был создан для ячеек:<br>         
 *  RXBaseCell<br>
    * -(его наследников)<br>
 * RXBeginCell<br>
 * RXMiddleCell<br>
 * RXEndCell <br>




### Описание свойств

![](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/ImagesForWiki/RXCheckPoint-Desc.png)

```objectivec
RXCheckPoint* checkPoint
``` 
- это тот самый круг с картинки. Этот объект является наследником UILabel.
Поэтому он может отображать текст.В стандартной реализации следующие стили вставляют текст в (checkPoint). А точнее порядковый номер каждой инструкции: <br>        
         RXProgressBarStyle3<br>
         RXProgressBarStyle4<br>
     
<br>Также  (checkPoint) поддерживает два варианта закругления (полная окружность, и легко закругленный квадрат), за это отвечает свойство RXRoundDegree roundType.

```objectivec
@interface RXCheckPoint : UILabel

@property (nonatomic, assign) RXRoundDegree roundType;

@end
```

![](https://raw.githubusercontent.com/m1a7/RXProgressBar/master/Documentation/ImagesForWiki/RXBeforeLine-Desc.png)

```objectivec
@property(strong,nonatomic) RXBeforeLine* lineBeforePoint;
@property(strong,nonatomic) RXAfterLine*  lineAfterPoint;
``` 
 Эти свойства отвечают за вертикальные линии над окружностью (checkPoint) и после нее.
 Каждый из объектов lineBeforePoint и lineAfterPoint возможно кастомизировать, задать отступы, цвет и т.д. 
___
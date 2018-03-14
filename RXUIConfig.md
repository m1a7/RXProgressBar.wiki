
## How it works:



```objectivec
RXProgressBar* bar = [[RXProgressBar alloc] initWithCollectionPB: self.pbCollection 
                                   addAdditionalBeginAndEndCells: YES];
```

### You have 2 path:
 1. Set standart UI Style 
 2. Set private custom UI Style

<br>
<br>

 ### 1. First path:
 
```objectivec      
    // Select ui style for our RXProgressBar
    bar.configUI       = [[RXUIConfig alloc] initConfigWithStyle: RXProgressBarStyle5];
```

<br>
__
<br>    

 ### 2. Second path:

```objectivec   
    bar.configUI       = [[RXUIConfig alloc] initConfigWithCustomStyle:^(RXUIConfig *config) {
        // Follow this style.
        config.widthPercentCheckPointAndLine     = 10.f;
        config.widthPercentInstructionAndGallary = 90.f;
        config.mainLabelFont = [UIFont fontWithName:@"Arial" size:12.f];
        
        // General property
        config.mainLabelFontColor      = [UIColor yellowColor];
       
        config.backgroundColorForCell          = [UIColor darkGrayColor];
        config.backgroundColorForDoneCell      = [UIColor darkGrayColor];
        config.backgroundColorForProcessCell   = [UIColor darkGrayColor];
        config.backgroundColorForWaitingCell   = [UIColor darkGrayColor];
        
        // CheckPoint - Done State
        config.doneCheckPointBackgroundColor = [UIColor whiteColor];  // Background Color - Green
        config.doneCheckPointBorderColor     = [UIColor lightGrayColor];  // Color Border
        config.doneCheckPointBorderWidth     = 0.5f;                                        // Width Border
        
        // CheckPoint - InProcess State
        config.inProcessCheckPointBackgroundColor  = [UIColor purpleColor];                        // Background Color
        config.inProcessCheckPointBorderColor      = [UIColor redColor ];  // Color Border
        config.inProcessCheckPointBorderWidth      = 1.5f;                                        // Width Border
        
        // CheckPoint - InWaiting State
        config.inWaitingCheckPointBackgroundColor = [UIColor redColor];  // Background Color
        
        // Shared properties for CheckPoint
        config.checkPointRoundDegree = RXRoundCircle;
        
        // LineColor - Done State
        config.doneLineColorBackgroundColor = [UIColor blueColor];      // Background Color
        // LineColor - InProcess State
        config.inProcessLineColorBackgroundColor = [UIColor brownColor];  // Background Color
        // LineColor - InWaiting State
        config.inWaitingLineColorBackgroundColor = [UIColor orangeColor];  // Background Color
        
        // Shared properties for LineColor
        // LineCololr Top & Bottom offset In Percent
        config.percentOffsetFromTop    = 0;
        config.percentOffsetFromBottom = 0;
    }];
```
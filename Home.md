Welcome to the Power_Button-Mobile-Game-Controller wiki!

###What is Power_Button?
Power_Button is a stage based button that allows the user to input different levels of power by holding the button.
The amount of time it takes for the button to move onto the next stage is specified within the update function. On each stage change the stage number increases and the fillColor of the button changes to a different color. It is recommended Power_Buttons stage count does not exceed 5.

###How Do i use it?
Download the project onto your desktop, Copy the "PowerButton .h/.m" files and paste them into your project. Once that is completed make an instance of the button in your GameScene file and add these variables in the GameScene's interface 
    
    @property (nonatomic) NSTimeInterval lastStageChange;
    @property (nonatomic) NSTimeInterval lastUpdateTimeInterval;
    
add this code into the GameScene's update function
    
    // Handle time delta.
        // If we drop below 60fps, we still want everything to move the same distance.
        CFTimeInterval timeSinceLast = currentTime - self.lastUpdateTimeInterval;
        self.lastUpdateTimeInterval = currentTime;
        if (timeSinceLast > 2) { // more than a second since last update
            timeSinceLast = 2.0 / 60.0;
            self.lastUpdateTimeInterval = currentTime;
        }
        [self updateWithTimeSinceLastUpdate:timeSinceLast];
    
Finally add this Method below the GameScene's update method
    
    - (void)updateWithTimeSinceLastUpdate:(CFTimeInterval)timeSinceLast {
        self.lastStageChange += timeSinceLast;
        if (self.lastStageChange > 2) {
            self.lastStageChange = 0;
            [self.powerButton updateStage];
        }
    }

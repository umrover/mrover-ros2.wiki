# Click IK: Click-to-Move Arm Control


**Problem**: We currently only use the costmap to avoid obstacles when in `WaterBottleSearchState`, but we anticipate there possibly being obstacles during other parts of the auton mission.
In conjunction with the IK arm controller system we want to implement Click IK, a way for operators to click on a point and have the arm move there. The arm controller currently supports position control, velocity control, and typing modes, but requires manual coordinate input or pre-programmed positions. Operators need a more intuitive way to control the arm during missions, especially when precise positioning is required for tasks like object manipulation or sample collection.
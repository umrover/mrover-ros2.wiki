Pure Pursuit is a geometric path tracking built around the idea of "chasing" a lookahead point on the path ahead of it and then computing a curvature and corresponding angular velocity for the rover to drive along a circular arc that will intercept that lookahead point. Read more about that [here](https://wiki.purduesigbots.com/software/control-algorithms/basic-pure-pursuit). 
> [!NOTE]
> This design specification initially utilizes proportion control for computing the angular velocity for the rover to follow to get to the lookahead point. However, as mentioned above, we want to use the original pure pursuit implementation, which computes angular velocity based off a curvature. Details on it are at the bottom of the page so please read ahead before beginning full implementation.

<img width="346" height="261" alt="Screenshot 2025-10-10 at 9 11 32 PM" src="https://github.com/user-attachments/assets/a914dfdc-40a8-4f55-bc5d-ceb7014d883d" />
<img width="291" height="177" alt="Screenshot 2025-10-10 at 9 11 49 PM" src="https://github.com/user-attachments/assets/2279dfa2-f2cc-48f4-a9a6-376064f295e3" />

RailDriver is computationally intensive for an Expression2 script.
This is because RailDriver uses a PIDF control loop to manage your locomotive's speed, throttle, braking, acceleration & deceleration. The control loop continuously runs in real-time, even when your locomotive is not moving.

A speed reference is fed into the control loop from both the front & rear bogeys of your locomotive. This is how your locomotive knows how fast it's actually going. The control loop will make all the necessary adjustments to maintain your desired speed, regardless of the track's conditions.
Additionally, there is a gradient assist to the control loop, which provides information about how steep the track gradient is. This gradient assist helps with climbing & descending a hill, & prevents the locomotive from running away.

RailDriver has a vast amount of checks-&-balances in place to ensure that everything is running smoothly & reliably at all times.

All of this equates to RailDriver's average ops count being around 1950~2000 ops. I strongly advise you either use `wire_expression2_unlimited 1` or you set your Expression2 soft & hard quotas accordingly.

If you get a `RailDriver Tick Quota Exceeded` error, it is likely that your Tick Quota is too low.
Increase your Tick Quota to at least 50,000 or higher by typing `wire_expression2_quotatick 50000` into Garry's Mod's console, followed by `wire_expression2_reload`.
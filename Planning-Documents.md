# Vision

Most of we do in Targeted Learning boils down to two basic tools: Super Learner, and TMLE. While there is a wide variety of algorithms that fall under this umbrella, there are enough common details that it should be possible to implement a general framework that can be used to implement a wide range of TL Learning methods in a unified way. Done correctly, a common architecture or framework will make it easier for us to implement new TL methodologies as they’re developed, and a unified user interface make it easier for users to apply these different methodologies to their dataset. Implementing a new method and making it available to users would be a matter of implementing only the components that distinguish it from existing TL practice, by developing against a well-documented framework. These new components can then be added to the larger TL software package.

# Implementation Details

We'll break this project into smaller projects, and detail the design of each separately.

* [[Super Learner | Super Learner Design]]
* [[TMLE | TMLE Design]]
* [[TMLE User Interface | TMLE-UI Design]]
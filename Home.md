Welcome to the MBlue wiki!

# Motivation
It is relatively common to utilize a embedded OS(such as FreeRTOS, μC/OS) in a IOT or other smart-hardware projects. 
And it is also a good way to make sure that core operations of our system are splitted into different tasks with different priorities becase we know that if our system is well organized it is less likely for us to meet strange problems in final part of our development cycle such as system hang, multi-thread issue. 
Unfortunately, when complexity of our projects grows, we usually found it painful to handle plenty of asynchronous messages(timers, semaphores, mailbox and etc.), which leads to cumbersome and unmaintainable code. 
So I think if I can build a framework to manage these boring relation between different tasks so that we can write clean and portable bussiness code. 
Then MBlue was born.

# RoadMap
0.9 Linux Port(current version)

1.0 add FreeRTOS Port

1.1 better debug support
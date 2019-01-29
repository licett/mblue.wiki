Welcome to the MBlue wiki!

# Motivation
It is relatively common to utilize a embedded OS(such as FreeRTOS, μC/OS) in a IOT or other smart-hardware projects. 
And it is also a good way to make sure that core operations of our system are splitted into different tasks with different priorities becase we know that if our system is well organized it is less likely for us to meet strange problems such as system hang, multi-thread issues in final part of our development cycle. 
Unfortunately, when complexity of our projects grows, we usually found it painful to handle plenty of asynchronous messages(timers, semaphores, mailbox and etc.), which leads to cumbersome and unmaintainable code. 
So I think if I can build a framework to manage these boring relation between different tasks so that we can write clean and portable bussiness code. 
Then MBlue was born.

# RoadMap
* 0.9 Linux Port(current version)
* 1.0 add FreeRTOS Port
* 1.1 better debug support

# FAQ
1. What does the demo do?

    This demo creates three tasks(or threads)
* user task

    User task is where we usually place business code. Here user task calls log function over asynchronous Inter-task call. Please refer to the definition of LOGGER for more details. 
* bus task

    Bus task is a core service helping us to do some Inter-task calls. Meanwhile, bus task also acts as a router in MBlue to send different messages to matching tasks.
* log task

    Log task is a background service(low priority task) and it is easy to see that it receives messages from other tasks and flush information to terminal, files or servers.

    Actually, there are two major roles in MBlue
* scenarios(user task)
* services(user services and system services).

There is only one scenario named "simple_scenario" and two services named "system_bus" and "log" in this demo. And this is a typical model for most embedded projects as well. Business code in scenarios usually calls operations within services over MBlue IPC, and receives subscribed events from other services. If the complexity of project grows, we can try to add a few new services to the project such as flash services that implements all operations of flash.  

2. pros and cons

    pros
* easy to change hardware platform and do cost down
* get great convenience to write business code based on IPC and SUB/PUB bus

    cons
* more flash and ram consumption
* need to be familiar with MBlue(usually several days)
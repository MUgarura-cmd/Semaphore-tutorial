# Semaphore-tutorial
RTOS Priority Inversion Demo Demonstrates priority inversion problem in FreeRTOS using STM32F446RE. Three tasks (HPT, MPT, LPT) share a semaphore resource. Shows how a high-priority task gets blocked by a lower-priority one due to a medium-priority task preemption. Includes UART debug output to visualize the issue. 

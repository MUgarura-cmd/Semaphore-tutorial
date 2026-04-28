# Semaphore-tutorial
RTOS Priority Inversion Demo Demonstrates priority inversion problem in FreeRTOS using STM32F446RE. Three tasks (HPT, MPT, LPT) share a semaphore resource. Shows how a high-priority task gets blocked by a lower-priority one due to a medium-priority task preemption. Includes UART debug output to visualize the issue. 
 Observed Behavior
When you run this code, you'll observe:
LPT locks the semaphore and starts using the resource
HPT tries to acquire the semaphore but gets blocked
MPT preempts LPT (since MPT has higher priority than LPT)
MPT runs for a long time, preventing LPT from finishing
HPT remains blocked even though it has the highest priority

Expected Execution Order vs Actual:

Expected: HPT → MPT → LPT
Actual: LPT (starts) → MPT (preempts and runs) → LPT (finishes) → HPT (finally runs)


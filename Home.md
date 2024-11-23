Welcome to the Operating-Systems wiki!

The following wiki contains the foundational operating systems terms, definitions, visuals, and sources required for the Terms Project (T01).

Sections 1-4 and 12 covered by Sly. Sections 5-8 and 11 are covered by me (Brett).

### **Section 5. Deadlock**
A deadlock occurs in a system when a group of processes becomes stuck in a state where none of them can proceed because each process is waiting for a resource that another process in the group holds. For example, if process A is holding resource X and waiting for resource Y, while process B holds resource Y and waits for resource X, neither process can proceed, resulting in a deadlock. Deadlocks typically arise in scenarios involving shared resources and competing processes.

![image](https://github.com/user-attachments/assets/250db8b5-42f5-4ac0-8565-f87517dc207b)

"Introduction of Deadlock in Operating System." GeeksforGeeks, n.d., [https://www.geeksforgeeks.org/ introduction-of-deadlock-in-operating-system/](https://www.geeksforgeeks.org/%20introduction-of-deadlock-in-operating-system/). Accessed 22 Nov. 2024.

## Deadlock Detection
Deadlock detection refers to the process of identifying deadlocks after they have occurred in a system. It involves monitoring the state of the system, examining the allocation of resources, and checking whether a circular wait condition exists among the processes. If a deadlock is detected, recovery techniques (e.g., preempting resources or terminating processes) must be applied to resolve it. Deadlock detection often uses algorithms based on Resource Allocation Graphs (RAGs) or banker-like simulations to find cycles in the dependency.

"Introduction of Deadlock in Operating System." GeeksforGeeks, n.d., [https://www.geeksforgeeks.org/ introduction-of-deadlock-in-operating-system/](https://www.geeksforgeeks.org/%20introduction-of-deadlock-in-operating-system/). Accessed 22 Nov. 2024.

![image](https://github.com/user-attachments/assets/7dffca2a-685d-42ef-9d54-9a0d81f96e24)

"Deadlock Detection and Recovery in Operating System Notes." BYJU'S, n.d., https://byjus.com/gate/deadlock-detection-and-recovery-in-operating-system-notes/. Accessed 22 Nov. 2024.

## Deadlock Prevention
Deadlock prevention involves designing a system to ensure that at least one of the necessary conditions for deadlock (mutual exclusion, hold and wait, no preemption, and circular wait) cannot occur. By breaking one or more of these conditions, deadlocks are prevented from arising.
Deadlock prevention is a strategy to ensure that at least one of the necessary conditions for a deadlock to occur is never satisfied. There are four conditions for a deadlock:
1.	Mutual Exclusion: Some resources can only be held by one process at a time.
2.	Hold and Wait: A process holding one resource is waiting to acquire additional resources held by others.
3.	No Preemption: Resources cannot be forcibly taken from a process.
4.	Circular Wait: A circular chain of processes exists where each process is waiting for a resource held by the next process in the chain.
Prevention strategies involve:
• Eliminating hold and wait by forcing processes to request all resources upfront.
• Allowing preemption by taking resources away from a process.
• Imposing a strict order on resource requests to prevent circular waits.

"Introduction of Deadlock in Operating System." GeeksforGeeks, n.d., [https://www.geeksforgeeks.org/ introduction-of-deadlock-in-operating-system/](https://www.geeksforgeeks.org/%20introduction-of-deadlock-in-operating-system/). Accessed 22 Nov. 2024.

![image](https://github.com/user-attachments/assets/bbbbd814-5dca-4b1f-b073-b092be0c745e)

"OS Deadlock Prevention." Javatpoint, n.d., https://www.javatpoint.com/os-deadlock-prevention. Accessed 22 Nov. 2024.

## Deadlock Avoidance
Deadlock avoidance requires a system to make decisions dynamically to ensure that it remains in a safe state, where no deadlocks can occur. This is achieved by careful resource allocation based on future resource needs of processes. For this purpose, the Banker’s Algorithm is commonly used. Deadlock avoidance requires knowledge of processes' maximum resource requirements, which is not always feasible in practice.

"Introduction of Deadlock in Operating System." GeeksforGeeks, n.d., [https://www.geeksforgeeks.org/ introduction-of-deadlock-in-operating-system/](https://www.geeksforgeeks.org/%20introduction-of-deadlock-in-operating-system/). Accessed 22 Nov. 2024.

## Banker’s Algorithm
The Banker’s Algorithm is a resource allocation and deadlock avoidance algorithm introduced by Edsger Dijkstra. It works by simulating the allocation of resources and determining whether the system will remain in a safe state. Key components:
1.	Available: The number of resources currently available.
2.	Max: The maximum demand of each process.
3.	Allocation: The resources currently allocated to each process.
4.	Need: Calculated as Max – Allocation.
The algorithm ensures that resources are allocated only if:
• The system will remain in a safe state after allocation.
• All processes can eventually complete without entering a deadlock.

![image](https://github.com/user-attachments/assets/7e93bf6b-7fc4-459a-901e-4a6317445071)

"Banker's Algorithm in Operating System." GeeksforGeeks, n.d., https://www.geeksforgeeks.org/bankers-algorithm-in-operating-system-2/. Accessed 22 Nov. 2024.

## Resource Allocation Graphs (RAG)
A Resource Allocation Graph is a graphical representation of processes, resources, and their relationships in a system. It is a directed graph where:
•	Processes are represented as circles.
•	Resources are represented as squares.
•	Edges from a process to a resource indicate resource requests.
•	Edges from a resource to a process indicate allocated resources.
A cycle in a RAG indicates a potential deadlock, and if each resource in the cycle has only one instance, the system is definitely in a deadlock.
![image](https://github.com/user-attachments/assets/91c05bb4-b47b-49bf-bc78-acffe3c7c98c)
![image](https://github.com/user-attachments/assets/58db1b03-a80f-480a-bb1a-72103cda3996)
"Resource Allocation Graph (RAG) in Operating System." GeeksforGeeks, n.d., https://www.geeksforgeeks.org/resource-allocation-graph-rag-in-operating-system/. Accessed 22 Nov. 2024.

## Circular Wait
Circular Wait is one of the necessary conditions for a deadlock. It occurs when a set of processes {P1, P2, ..., Pn} exists such that:
•	P1 is waiting for a resource held by P2.
•	P2 is waiting for a resource held by P3.
•	...
•	Pn is waiting for a resource held by P1.
The circular dependency creates a situation where no process in the chain can proceed.

![image](https://github.com/user-attachments/assets/d583acd7-e0be-44c7-a91a-04f28dc9e9a9)

"Introduction of Deadlock in Operating System." GeeksforGeeks, n.d., [https://www.geeksforgeeks.org/ introduction-of-deadlock-in-operating-system/](https://www.geeksforgeeks.org/%20introduction-of-deadlock-in-operating-system/). Accessed 22 Nov. 2024.

## Hold and Wait
Hold and Wait refers to a condition in which a process is holding at least one resource while simultaneously waiting to acquire additional resources that are currently held by other processes. This condition is one of the contributing factors to deadlocks, as it can create resource contention and interdependencies among processes. To prevent this condition, systems may enforce policies requiring processes to request all resources upfront or release held resources before requesting additional ones.

![image](https://github.com/user-attachments/assets/63fbed97-5570-429a-86fa-f16257b45aa2)

"Introduction of Deadlock in Operating System." GeeksforGeeks, n.d., [https://www.geeksforgeeks.org/ introduction-of-deadlock-in-operating-system/](https://www.geeksforgeeks.org/%20introduction-of-deadlock-in-operating-system/). Accessed 22 Nov. 2024.

"Conditions for Deadlock in Distributed System." GeeksforGeeks, n.d., [https://www.geeksforgeeks.org/ conditions-for-deadlock-in-distributed-system/](https://www.geeksforgeeks.org/%20conditions-for-deadlock-in-distributed-system/). Accessed 22 Nov. 2024.

<h1 align="center">🧠 Philosophers</h1>
<p align="center"> 42 School project focused on concurrency, thread synchronisation, and resource management in C.</p>

The project implements the classic **Dining Philosophers Problem**, where multiple philosophers share a limited number of forks while alternating between thinking, eating, and sleeping.

The main challenge is to manage shared resources safely while preventing deadlocks, minimising starvation, and avoiding data races.

----------------------------------------

<h2>🎯 Project Objectives</h2>

* Understanding multithreading and concurrent execution.
* Implement synchronisation using mutexes.
* Manage shared resources between multiple threads.
* Prevent deadlocks and minimize starvation.
* Monitor philosopher lifetimes and meal schedules.
* Handle precise timing and simulation termination.
* Ensure safe memory management and thread cleanup.

----------------------------------------

<h2>⚙️ Technologies</h2>

* **Language:** C
* **Threads:** POSIX Threads (pthread)
* **Synchronization:** Mutexes
* **Timing:** `gettimeofday`, `usleep`
* **System:** UNIX/Linux

----------------------------------------

<h2>🍽️ The Dining Philosophers Problem</h2>

The simulation consists of philosophers sitting around a circular table, with one fork placed between each pair of neighbouring philosophers.

Each philosopher alternates between three states:

* **Thinking**- The philosophers prepares for the next meal without using any forks.
* **Eating**- The philosopher must acquire both neighbouring forks before eating.
* **Sleeping**- The philosopher must acquire resets after completing a meal.

Since forks are shared resources, philosophers must coordinate their access to them through synchronization mechanisms.

The simulation terminates when a philosopher dies from starvation or when every philosopher reaches the required number of meals, if an optional meal limit is provided.

----------------------------------------

<h2>📌 Program Arguments</h2>
The program accepts the following arguments:

| Argument                                  | Description                               |
|-------------------------------------------|-------------------------------------------|
| number_of_philosophers                    | Number of philosophers and forks.         |
| time_to_die                               | Maximum time a philosopher  can survive without eating. |
| time_to_eat                               | Time required to complete a meal.         |
| time_to_sleep                             | Time spent sleeping after eating.         |
| number_of_times_each_philosopher_must_eat | Optional meal limit for each philosopher. |

All time values are expressed in milliseconds.

<h3> Exemple: </h3>

* Starts a simulation with 5 philosophers, an 800ms starvation limit, and a 200ms eating duration, and a 200ms sleeping duration.
    `./philo 5 800 200 200`

* With an optional meal limit:
  `./philo 5 800 200 200 7`

  
  -> Each philosopher must eat seven times for the simulation to terminate normally.

----------------------------------------

<h2>🧶 Thread and Concurrent Execution</h2>

Each philosopher is represented by an independent three created using *POSIX Tread (pthread)*.

Threads execute concurrently within the same process, sharing its memory space and access to common simulation resources. However, each thread has its own stack, execution state, and instruction flow.

This allows philosophers to perform their routines independently while interacting with shared resources.

<h2>Thread Management</h2>
The program:

1. Creates one thread for each philosopher.
2. Assigns each thread its philosopher routine.
3. Allows philosophers to executed their routines concurrently.
4. Monitors the simulation for starvation and termination conditions.
5. Waits for the treads to finish.
6. Releases all allocates resources and synchronization objects.

Concurrency allows multiple philosophers to make progress independently while competing for shared resources. 













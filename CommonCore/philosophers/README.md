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

<h3>Thread Management</h3>
The program:

1. Creates one thread for each philosopher.
2. Assigns each thread its philosopher routine.
3. Allows philosophers to executed their routines concurrently.
4. Monitors the simulation for starvation and termination conditions.
5. Waits for the treads to finish.
6. Releases all allocates resources and synchronization objects.

Concurrency allows multiple philosophers to make progress independently while competing for shared resources. 

----------------------------------------

<h2>🔒 Mutexes and Synchronization</h2>
Mutexes are used to protect shared resources and coordinate access between threads.

Without synchronization, multiple threads could modify shared data simultaneously, resulting in race conditions, inconsistent states, or undefined behaviour.

<h3>Fork Protection</h3>
Each form is protected by an individual mutex.

Before eating, a philosopher must acquire both neighbouring forks.

The mutexes ensure that only one philosopher can hold a given fork at a time.

Once the philosopher finishes eating, both forks are released, allowing neighbouring philosophers to complete for them again.

<h3>Shared Data Protection</h3>

Mutexes may also be used to protect shared simulation data, including:

* last meal timestamps.
* Simulation termination status.
* Meals counters.
* Shared output operations.

Proper synchronization ensures that shared data remais consistent and that concurrent operations do not interfere with each other.

----------------------------------------

<h2>🔁 Philosopher Routine</h2>
Each philosopher executes a continuous routine until the simulation terminates.

<h3> 1. Thinking </h3>
The philosopher prepares for the next meal and waits before attempting to acquire forks.

<h3> 2. Acquiring Forks</h3>
The philosopher attempts to acquire both neighbouring forks.

Both forks must be available before eating can begin.

<h3> 3. Eating </h3>
Once both forks are acquired:

* The philosophers announces that are eating.
* The last meal timestamp is updated.
* The eating duration is simulated.
* The philosophers holds both forks throughout the meal.

<h3> 4. Releasing Forks</h3>
After eating, the philosopher releases both forks.

This allows neighbouring philosophers to acquire the resources needed to eat.

<h3> 5.Sleeping </h3>
The philosophers sleeps for the configured duration.

<h3> 6. Repeating </h3>
After sleeping, the philosopher returns to thinking and continues the cycle until the simulation ends.

----------------------------------------

<h2>⚠️ Deadlocks and Starvation</h2>
Concurrency introduces several challenges that must be handled carefully.

<h3>Deadlock</h3>
A deadlock occurs when multiple threads wait indefinitely for resources held by one another.

For example, if every philosopher acquires one fork and waits for the second, nobody can continue eating.

This situation can occur when resource acquisition follows a circular waiting pattern.

<h3>Starvation</h3>
Starvation occurs when a philosopher repeatedly fails to acquire the resources needed to eat while other philosophers continue making progress.

Even when the simulation has no deadlock, unfair resource allocation or scheduling can cause and individual philosopher to starve.

<h3>Deadlock Prevention</h3>
The implementation uses synchronization and resource-management strategies to reduce the risk of deadlocks.

A philosopher that cannot acquire both forks releases any fork already acquired and reduce the retries after a shot delay.

Small pauses using *usleep* can reduce contention between threads and limit aggressive resource acquisition.

However, these mechanisms alone do not guarantee starvation prevention or strict fairness.

----------------------------------------
<h2>⏱️ Time Management</h2>
The simulation relies on timing mechanisms to track philosopher activities and detect starving.

###☠️ *time_to_die*
Defines the maximum time a philosopher can survive without eating.

If the elapsed time since the last meal exceeds this limits, the philosopher is considered dead.

###🍽️ *time_to_eat*
Defines the duration of a meal.

During the period, the philosopher holds both forks.

###💤 *time_to_sleep*
Defines the duration of the sleeping phase after eating.

<h3>Last Meal Tracking</h3>
Each philosopher maintains a timestamp representing the start of their most recent meal.

A monitoring routine periodically checks the elapsed time since each philosopher's last meal to determine whether the starvation limit has been exceeded.

The simulation also tracks meal counts when an optional eating limit is provided.

----------------------------------------

<h2>🧹 Cleanup and Termination</h2>
When the simulation ends, all resources must be released safely.

The cleanup process includes:

* Waiting for created threads to finish using `pthread_join`.
* Destroying initialized mutexes using `pthread_mutex_destroy`.
* Freeing allocated philosopher structures.
* Releasing shared simulation data.
* Ensuring no thread continues accessing freed memory.

Proper cleanup prevents memory leaks, synchronization errors, and invalid memory access after termination.

----------------------------------------

<h2>🛠️ Skills Developed</h2>

* Multithreading with POSIX Treads.
* Thread synchronization and mutex management.
* Shared resource protection.
* Deadlock prevention strategies.
* Starvation and concurrency and prevention.
* Time measurement and scheduling.
* Concurrent program design in C.
* Memory management and tread lifecycle control.

----------------------------------------

<h2>💡Key Takeaways</h2>

The **Philosophers** project demonstrates how concurrent threads must coordinate access to shared resources while maintaining safe and predictable execution.

It provides practical experience with threads, mutexes, timing mechanisms, and synchronisation strategies, forming a foundation for understanding more complex concurrent systems.

The project highlights the importance of resource management, synchronisation, and careful scheduling when designing multithreaded applications.

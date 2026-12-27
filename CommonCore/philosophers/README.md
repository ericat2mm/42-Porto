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

| Argument | Description |
|----------|-------------|
| number_of_philosophers | Number of philosophers and forks. |
| time_to_die | Maximum time a philosopher  can survive without eating. |
| time_to_eat | Time required to complete a meal. |
| time_to_sleep | Time spent sleeping after eating. |
| number_of_times_each_philosopher_must_eat | Optional meal limit for each philosopher. |

# TCP/IP Thread
This class allows asynchronous interaction with the PLC without interupting the main UI Thread.

## introduction to multithreading
Threading can be useful in a single-processor system by allowing the main execution thread to be responsive to user input, while the additional worker thread can execute long-running tasks that do not need user intervention in the background. Threading in a multiprocessor system results in true concurrent execution of threads across multiple processors and is therefore faster. However, it requires more careful programming to avoid non-intuitive behavior such as racing conditions, deadlocks, etc.

<div style="text-align:center">
<figure><img src="images/3/multithread.gif"><figcaption>Multithreading visualized</figcaption></figure></div>
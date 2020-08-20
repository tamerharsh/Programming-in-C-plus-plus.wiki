## Multithreading


Boost async concepts.
Async means , Example :- A thread is requested to complete a task say fetching data from server but while this operation/ process happens next line of code still continues to execute , meaning if its GUI while fetching the data from the server still you can access the other part of the GUI.

BOOST async
### io_context
To use boost async  one has to use boost::asio::io_context object which communicates with the OS for any IO operation that has to happen.
example tcp.

' boost::asio::io_context io; 
 

fix here the picture of story of boost::asio cppcon.

some multithreading points from java.

Concept of multithreading.
How to make threads.
// three methods 
1. Function pointer 
2. lambda 
3. Functors

std::thread library for defining threads. codesbay youtube
std::thread th{some_function, params};
 passing arugumets by ref.
std::thread th{some_function, std::ref{param_var_name}};
//using lambda
std::thread th{[](){}};


Promise and await, future.
promise <<Future  

# Correct usage of synchronization primitives

    - Prefer lock_guard over unique_lock where possible
    - Use smart lock wrappers instead of raw std::mutex
    - Use a dedicated mutex for blocking concurrent Call operations
    - All waits on condition variables must use a predicate



Concept of Std::condition variable OS perspective.

atomic operations youtube link IITB 
std::atomic 
std::atomic.load etc..

What are callbacks?
[What are callbacks?](https://codeburst.io/javascript-what-the-heck-is-a-callback-aba4da2deced)

JavaScript callback [javascript callback ](https://javascript.info/callbacks)
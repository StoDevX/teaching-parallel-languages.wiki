[Rust](https://www.rust-lang.org) is a modern systems language. What makes it interesting is the low level access you can have (just like C) except you also get useful abstractions (as in high level languages like Python) but with no run time cost (so it's just as fast as C)!

We're going to look at the basics of multi-threaded programming in Rust, use it to speed up computations, and finally look at some concurrency issues that might come up in more complex situations such as in the classic dining philosophers problem.

### Instructor Notes

We're using the hosted version of the [Rust Playground](https://play.rust-lang.org/) to run the given code samples. This is so that students can get started right away without wasting precious classroom time on set up. It also allows everyone to access a highly parallel architecture regardless of the specs of their personal machine.

Since this is a globally hosted platform, there are possible issues such as it being slow if many others are using it at the same time. It is also limited in the execution time and memory of programs. In the future, we'd like to host our own version of the [open source platform](https://github.com/integer32llc/rust-playground/) so that we can control the available resources. Another great feature would be to embed the code and its execution directly in the book. For example, you can run code directly in the [webpage of the Rust front page](https://www.rust-lang.org/en-US/). Here's what an example would look like:

![Embedded Rust Example](https://raw.githubusercontent.com/StoDevX/teaching-parallel-languages/master/media/embedded_rust_example.png)

This code example shows that without calling `join`, the program will exit without waiting for the threads to finish executing. 

### Part 1 - The Basics

* How to run a basic Rust program.
* How to spawn threads.
* How to call join to wait. 

### Part 2 - Message Passing

* How to send messages between threads 

### Part 3 - Computing Area Under Trapezoids

[Here](https://play.rust-lang.org/?gist=7e246ec07d0debab5122060acc88717a&version=stable&mode=debug) is the trapezoid problem implemented in Rust, following the steps from the [C++ tutorial](https://www.cs.stolaf.edu/wiki/index.php/Trapezoid_Tutorial) except it's running in the browser! 

### More Ideas

* We can count the frequency of the 150 million digits of Pi as shown [here](https://ipyparallel.readthedocs.io/en/latest/demos.html).
* Follow the [dining philosophers guide](https://doc.rust-lang.org/1.2.0/book/dining-philosophers.html) from the Rust book. It walks you through a deadlock and how to fix it. 
* Creating the [Game of Life](https://stogit.cs.stolaf.edu/pdc-f16/rust) as well is a really fun and visual project. 
## 1.1

![](assets/1.png)

## 1.2

![](assets/2.png)

We can see that despite even though we placed the `hey hey` print *after* spawning the task, it still gets executed first. This shows that the task doesn't get run until it's actually needed, which we control by calling `executor.run()`.

## 1.3

Results over three `cargo run`s:

![](assets/3_1.png)
![](assets/3_2.png)
![](assets/3_3.png)

Note that in all three executions, after completing all prints, the program never terminates naturally, so each time I had to interrupt it with Control + C.

We can see that in all three runs, the `done` prints show up on different orders.

## 1.1

![](assets/1.png)

## 1.2

![](assets/2.png)

We can see that despite even though we placed the `hey hey` print *after* spawning the task, it still gets executed first. This shows that the task doesn't get run until it's actually needed, which we control by calling `executor.run()`.

## 1.3

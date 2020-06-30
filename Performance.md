The [**Zenoh**](http://zenoh.io) distribution includes simple tests to check the performance. We recommend you take a look at these examples, and appreciate that to ensure we deliver numbers that are close to what an user can experiment on similar hardware, we use the most user-friendly API to write these tests. In other terms, we do not play tricks trying to write convoluted or exotic code to gain performance. We write these tests as you should for usability and maintainability. 

# Building and Running Performance Tests
```
$ git clone git@github.com:eclipse-zenoh/zenoh.git
$ cd zenoh 
$ git checkout rust-master
$ cargo build --release
$ cargo build --release --examples

# then run the throughput benchmark

# run the subscriber
$ cargo run --release --example zn_sub_thr 

# run the publisher with <payload size> (1024 below) and locator 
# the locator will become optional  once  the rust version will also support  zenoh scouting 

$ cargo run --release --example zn_pub_thr  1024 tcp://127.0.0.1:7447
```

# Results
Where running the above tests on a System76 Linux Laptop  with an Intel Core i7-8565U processor we get the results reported below. Please do not hesitate to contact us on [Gitter](http://gitter.im/atolab/zenoh) if you have any questions. 

![](http://zenoh.io/img/perf/2020.05.24-mgs-sec.png)

![](http://zenoh.io/img/perf/2020.05.24-mbps.png)

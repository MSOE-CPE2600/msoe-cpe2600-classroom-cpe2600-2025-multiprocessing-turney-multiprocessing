# System Programming Lab 11 Multiprocessing
## Implementation update:
Used two for loops and fork to split image generation among a specified number of child processes. Added -p argument the specify number of processes. Updated scaling by implementing a zoom factor to slightly zoom in for each frame. Created a buffer to allow outfile names to be iterated.

note: ran with ./mandel -x -0.746415 -y -0.184298 -m 6996 -p \(processes\)

Process times:

1 process:      10m28s

2 processes:    9m20s

5 processes:    5m23

10 processes:   2m55s

20 processes:   1m55s

![6996 iterations graph](6996maxiterations.png)

process times \(no args\):

1 process:      5m36s

2 processes:    2m48s

5 processes:    1m14s

10 processes:   0m42s

20 processes:   0m41s

![no args graph](noargs.png)

## Results
Process times exponentially decreased for both runs. Improvements from 1 to 2 processes were greater without arguments, while overall performance was increased with more processes when more arguments were specified.

## Implementation update - Multi-threading
Process times \(no args\):

1 process 1 thread:         5m16s

2 processes 2 threads:      1m24s

5 processes 5 threads:      0m36s

10 processes 10 threads:    0m36s

20 processes 20 threads:    0m37s

<img width="752" height="451" alt="image" src="https://github.com/user-attachments/assets/97200466-4d3e-4c7c-a9ae-57c5a83176a2" />


Process times \(no args, threads + 4 processes\):

1 thread:       1m34s

2 threads:      0m51s

5 threads:      0m39s

10 threads:     0m34s

20 threads:     0m51s

<img width="752" height="452" alt="image" src="https://github.com/user-attachments/assets/7c8d3281-02ed-454f-b49a-1f00b887d9a1" />


## Results
Multi-threading was implemented by splitting the image into horizontal row chunks, and processing each chunk in parallel with each thread computing its own rows. Multi-threading appears to be more effective than multi-processing when it comes to this use case. However, this is due to mandelbrot calculations being considered "embarassingly parallel". The sweet spot for the most optimized calculation time seems to be 10 threads and 4 processes.

## Why doesn't the plugin support Furuno / Raymarine / Garmin Fantom ....

Well, simply because no owner of such a radar bothered to implement it.

In our experience, to implement a new radar you need to have three items at the the same time and place:

1. A radar of the desired type _with the means to control it_ such as a chart-plotter.
2. A software developer with at least some C++ skills. They don't need to be huge, as long as (s)he has the willingness to learn.
3. Lots of time to test, learn, adapt, recycle of #2.

We did the first implementation for the Navico Halo (very similar to the 4G) without the radar immediately available, with someone very helpful and responsive. But still, it is a slow and difficult process, also for the tester with the radar. He is loading version after version, returning log files and wireshark files time after time. As a developer you have a turnaround time of hours or days, instead of minutes for a single test. And remember that we are not programming from a specification, there is a lot of trial and error to specify the interface with the radar on the fly. 

## Oh yes but I really want one for my XXX radar

Well, sure, but we really want to go out sailing! Seriously, the person with the highest interest in adding one is one with that radar type on his/her boat, and they are the only ones that will do it. No-one else is going to spend days adding stuff that they cannot use themselves. Sorry, this is just how open source works.

## I will pay you

Well now, why didn't you say so? Seriously, if you have such ideas, you'd have to gift a radar and a chart plotter, and pay a reasonable amount per hour, and even then most of the developers won't be interested as they are short of this one substance already: time.


# CS230 Portfolio

Contents
========
- [Summary](#summary)
- [What went well](#what_went_well)
- [Process](#process)
- [Revisions](#revisions)
- [Interpreting user needs](#interpreting_user_needs)
- [Approach](#approach)

## Summary
- Briefly summarize The Gaming Room client and their software requirements. Who
  was the client? What type of software did they want you to design?

*The Gaming Room* markets a game called *Draw it or Lose it* that is loosely based
on the hit television game show *Win, Lose, or Draw*. Contestents take turns attempting
to guess what is being drawn by one of the players. *The Gaming Room* wants to
take the game, which is currently available only for Android, and make it available
on other platforms. They want players to be able to interact with each other
seemlessly regardless of the computing platform that they are playing from.

## What went well
- What did you do particularly well in developing this documentation?

Because I have been using Linux and FreeBSD for a long time already (over twenty
years on Linux) it ws quite easy for me to describe the benefits and details regarding
the use of Linux for the backend rather than the more common operating platforms
Windows and MacOSX. Most of what I wrote for those portions of the design document
was straight from my own personal experience and knowledge and didn't require any
further research.

## Process
- What about the process of working through a design document did you find helpful
  when developing the code?

The design document considerably narrowed the potential design choices that had
to be made, as some were already made and others were obvious based on the
requirements. Also, the document served as a sort of checklist, requiring answers
to specific questions that informed the design, such as how memory would be
managed by the application and the underlying operating system.

## Revisions
- If you could choose one part of your work on these documents to revise, what
  would you pick? How would you improve it?

The sections *Executive Summary* and *Requirements* deserve to be fleshed out in
more detail.

## Interpreting user needs
- How did you interpret the user’s needs and implement them into your software
  design? Why is it so important to consider the user’s needs when designing?

The game service backend was implemented with several techniques that I haven't
taken much advantage of before in order to meet the requirements of only one game
service entity existing at a time, with multiple uniquely name teams and players.
These techniques included the use of a Singleton for the GameService class, as well
as a number of variables that were placed in static memory.

One specific design choice was informed by the need to be able to quickly cycle
through a series of 200 roughly eight megabyte images. That number of images are
much too large taken all together to exist on the stack, but individually allocating
heap memory for each image would potentially lead to sluggish performance. The
solution was to hold an array of reusable image buffers and cycle through them,
loading images several in advance and marking them for reuse after they had been
displayed. These buffers could be allocated on the heap once, right at the startup
of the program, avoiding the need to repeatedly ask the operating system kernel
for more memory.

## Approach
- How did you approach designing software? What techniques or strategies would
  you use in the future to analyze and design a similar software application?

My normal approach to designing software has in the past involved designing the
data structures or classes that will be needed first, creating stub functions
to be filled out incrementally. Basically I just went right into the development
process without a lot of planning. Having an actual design document has advantages
in the form of increased organization, and much better communicates design choices
to others. This is likely a must when developing software for a customer rather
than for hobby projects. In that way, the course gave me a lot to think about, in
addition to introducing a few programming techniques and tricks that I hadn't
encountered much in the past.

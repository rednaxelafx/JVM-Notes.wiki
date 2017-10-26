The Oracle HotSpot VM GC team just announced "Project ZGC" this week. [1] The "Z Garbage Collector" is going to be a brand new GC implementation from Oracle that will work inside the HotSpot VM and provide low-latency in the 10ms range targeting large heap as large as multi-terabyte scale. This is a software-only implementation. There no public information on the details of it right now other than [1], but an educated guess is that it'll target Linux/x86-64 for now.

Also recently, IBM announced their "Pause-less GC" for IBM J9 and OpenJ9, under the `-Xgc:concurrentScavenge` flag. It's hardware accelerated on System z by the new z14 chip, and there's a software-only implementation in OpenJ9 for Linux/x86-64. [2][3][4][5][6]

In the z14 chip, there's a lightweight trapping mechanism called "Guarded Storage Facility" built into the hardware. The concept sounds similar to the one in Azul's Vega hardware, but I'm sure the details are vastly different. IBM claims that the Guarded Storage feature in z14 is a general purpose one, that using it for concurrent GC is just one (and well fitted) application. Interestingly, currently z14 only support 64 sections of Guarded Storage memory, most likely because of how limit of the trap mask bits they were willing to spend -- the minimal single-level encoding for 64 sections would take 6 bits, hmm, not bad; if you want to trade off for more sections with less bits, alternative encodings of the mask (e.g. two-level) could also be used.

Actually, Azul Vega's trapping instruction is fairly general purpose as well. It's a mask-and-trap load instruction, and software gets to register the trap handler. It's just that the whole stack was built for optimizing Java workloads, and there hadn't been other workloads to use that cool feature.

Both of these are certainly going to stir up a new round of interest in low-latency GCs for large heaps.

[Azul Systems](https://www.azul.com/) has been in the low-latency GC business for over 10 years now, with its first versions of products using the Pauseless GC Algorithm [7], with hardware acceleration in Azul's Vega hardware; and later a generational version of that algorithm, called "C4" (Continuously Concurrent Compacting Collector) [7], implemented in both later versions of the Azul VM for Vega, and in pure software targeting Linux/x86-64. The C4 GC in Zing JVM has been running in production serving lots of customers for years now, and is battle proven to be a mature collector.

Also in the arena, Red Hat's new [Shenandoah GC](http://openjdk.java.net/projects/shenandoah/) for the HotSpot VM, which has improved a lot in the past year, gradually growing into a stable and mature contender. And if we count the [Android Runtime](https://source.android.com/devices/tech/dalvik/) as a JVM-like thing, recent versions of it also offers a concurrent compacting GC for low-latency scenarios, called the "Concurrent Copying" collector [9].

Lots of players in town now. It's super exciting times for a VM enthusiast like me, especially when a lot of the collectors above are actually open source or in the process of being open sourced.

References:
* [1]: [CFV: New Project: ZGC](http://mail.openjdk.java.net/pipermail/announce/2017-October/000237.html)
* [2]: [Reducing Garbage Collection pause times with Concurrent Scavenge and the Guarded Storage Facility](https://developer.ibm.com/javasdk/2017/09/18/reducing-garbage-collection-pause-times-concurrent-scavenge-guarded-storage-facility/), Irwin D'Souza, IBM developerWorks
* [3]: [How Concurrent Scavenge using the Guarded Storage Facility Works](https://developer.ibm.com/javasdk/2017/09/25/concurrent-scavenge-using-guarded-storage-facility-works/), Irwin D'Souza, IBM developerWorks
* [4]: [Pause-Less GC for Improving Java Responsiveness](https://speakerdeck.com/vmm/pause-less-gc-for-improving-java-responsiveness), Charlie Gracie, [Virtual Machine Meetup 2017](http://vmmeetup.github.io/2017/)
* [5]: [z14 Guarded Storage and pause-"less" garbage collection](https://www-01.ibm.com/common/ssi/cgi-bin/ssialias?htmlfid=ZSV03564USEN), Anthony Saporito - z Systems Hardware Development talks about z14 Guarded Storage and pause-'less' garbage collection
* [6]: [Java With z14 Features Hardware Facilities for Secure, High-Performance Transaction Processing](http://ibmsystemsmag.com/mainframe/trends/modernization/java-z14-transaction/), IBM Systems Magazine
* [7]: [The Pauseless GC Algorithm](https://www.usenix.org/legacy/events/vee05/full_papers/p46-click.pdf), Cliff Click, Gil Tene, Michael Wolf, [VEE'05](http://research.ihost.com/vee/vee05/index.html)
* [8]: [C4: The Continuously Concurrent Compacting Collector](https://www.azul.com/files/c4_paper_acm2.pdf), Gil Tene, Balaji Iyengar, Michael Wolf, [ISMM'11](https://www.cs.kent.ac.uk/events/ismm/ismm11/)
* [9]: [Performance and Memory Improvements in Android Run Time (ART)](https://www.youtube.com/watch?v=iFE2Utbv1Oo), Google I/O 2017

https://github.com/GregBowyer/ManagedRuntimeInitiative/tree/master/MRI-J

https://github.com/GregBowyer/ManagedRuntimeInitiative/tree/master/MRI-J/hotspot/src/azshare/vm/gc_implementation/genPauseless
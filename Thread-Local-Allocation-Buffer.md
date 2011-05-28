TLAB in HotSpot

started to support thread local allocation since 1.3.0 (?)

originated from Apple as "Thread Local Eden (TLE)"?

the flag used to be UseTLE in 1.3.0 - 1.4.1

---

bump-pointer allocation scheme is fast and compact (no fragmentation)

a global allocation space would suffer from heap lock contention. so we've got TLAB

but the use of TLAB effectively breaks up the eden space into parts, and induces possible fragmentation

TLABWasteTargetPercent is an example of flags that deal with this kind of fragmentation

# Related

* [[PLAB]] in [[HotSpot]]
* [[Thread Local Area]] in [[JRockit]]
* [[Thread Local Heap]] in [[J9]]

# Links

Jon Masamitsu

* [A Little Thread Privacy Please](http://blogs.oracle.com/jonthecollector/entry/a_little_thread_privacy_please), 2006-01-13
* [The Real Thing](http://blogs.oracle.com/jonthecollector/entry/the_real_thing), 2006-08-15


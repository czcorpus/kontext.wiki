# [locking]


* type: **required**
* interface: **plugins.abstract.locking.AbstractLock**
* client-side code: **-**
* purpose: a global resource locking mechanism

This plug-in is used to access resources exclusively - currently only as a service for [conc_cache](#plugin_conc_cache). Please note that the implementation of a correct locking mechanism can be quite tricky. If you are not sure about locking issues and plan to use KonText in a high load environment we recommend you to stick with the *redis_locking* implementation.

<a name="locking.enter" href="#locking.enter">#</a> AbstractLock.<b>\_\_enter\_\_()</b>

Enters a critical section.

<a name="locking.exit" href="#locking.exit">#</a> AbstractLock.<b>\_\_exit\_\_(exc_type, exc_val, exc_tb)</b>

Exits a critical section.

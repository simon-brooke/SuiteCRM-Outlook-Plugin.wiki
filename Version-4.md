The problems with the plugin as it exists at present are

1. It's undocumented;
2. There are two quite separate overall control mechanisms, the callbacks and the state transition engine, which fight with each other;
3. It's massively too complicated;
4. Lots of things are done in multiple inconsistent ways.

Worse still, we have two current development branches - `3.0.11-develop`, which contains a lot of good stuff and is MUCH faster, but which SalesAgility do not have confidence in and is not currently being advanced, and `3.0.10-develop`, which is much slower and lacks a lot of the cleanup work that's gone into `3.0.11-develop`, but which the most recent release is based on and which is where current development is happening.

I believe that the time has come to treat version 3 as a 'proof of concept', rip it up entirely, and start again. I believe the objectives of the new build should be

1. [[Simplicity]];
2. [[The state-transition engine is sovereign]];
3. [[More consistent logging practice]];
4. [[Aggressive caching]].

An outline of the proposed architecture is given in [[Version 4 architecture]].
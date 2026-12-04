https://go.dev/ref/mem

# Channel communication
- A send on a channel is synchronized before the completion of the corresponding receive from that channel.
- The closing of a channel is synchronized before a receive that returns a zero value because the channel is closed.
- A receive from an unbuffered channel is synchronized before the completion of the corresponding send on that channel.
- The _k_th_ receive from a channel with capacity _C_ is synchronized before the completion of the _k_+_C_th_ send on that channel.
# Locks
- For any `sync.Mutex` or `sync.RWMutex` variable `l` and _n_ < _m_, call _n_ of `l.Unlock()` is synchronized before call _m_ of `l.Lock()` returns.
- For any call to `l.RLock` on a `sync.RWMutex` variable `l`, there is an _n_ such that the _n_th_ call to `l.Unlock` is synchronized before the return from `l.RLock`, and the matching call to `l.RUnlock` is synchronized before the return from call _n_+1 to `l.Lock`.
- A successful call to `l.TryLock` (or `l.TryRLock`) is equivalent to a call to `l.Lock` (or `l.RLock`). An unsuccessful call has no synchronizing effect at all. As far as the memory model is concerned, `l.TryLock` (or `l.TryRLock`) may be considered to be able to return false even when the mutex _l_ is unlocked.
# Once
- The completion of a single call of `f()` from `once.Do(f)` is synchronized before the return of any call of `once.Do(f)`.

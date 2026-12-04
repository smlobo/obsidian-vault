# Replicated State Machines
![[Replicated State Machine.png]]
- Consensus algorithms arise in the context of _replicated state machines_
- Replicated log contains same commands for all servers
	- state machine is deterministic so each state machine computes the same state
- Properties:
	- safety - no incorrect result under all non-Byzantine conditions
		- network delay & partitions
		- packet loss, duplication, & reordering
	- available - as long as a majority of servers are available
	- do not rely on timing to ensure log consistency
	- commonly the latency is a function of the slowest majority machine
		- slow minority servers have no impact
# Algorithm
3 independent sub projects
- Leader election
	- new leader must be elected when leader fails
- Log replication
	- leader must accept log entries & replicate them across the cluster
- Safety
	- if any server has applied a particular log entry to its state machine, then no other server may apply a different command for the same log index
## Basics
- Server states: ![[Server States.png]]
- Time terms: ![[Time Terms.png]]
## Leader Election
- Follower -> Candidate
	- `RequestVote RPC` sent to all servers
- Candidate wins?
	- -> Leader
	- sends `AppendEntries RPC` heartbeat to all servers
- Candidate gets `AppendEntries RPC`?
	- other Leader term >= Candidate term?
		- Yes: recognize leader; -> Follower
		- No: reject; == Candidate
- Candidate time out?
	- restart election
- Notes:
	- uses randomized election timeouts are rare (150-300ms)
## Log Replication
- Process
	- Client request contains a command
	- Leader appends command to its log as a new entry
	- Issues concurrent `AppendEntries RPC` to replicate the entry
	- Entry is `committed` when a majority of servers (Leader + Followers) have it
	- Leader then applies the command to its state machine
	- Returns the result to the Client
- Log index 7 committed: ![[Log Replication.png]]
- Raft **Log Matching Property**
	- if 2 entries in different logs have the same index and term, then they store the same command
	- if 2 entries in different logs have the same index and term, then the logs are identical in all preceding entries
- Normal operation logs are consistent
	- enforced by Leader `AppendEntries RPC` index & term of preceding log entry to the new entry
	- if no match, Follower refuses the new entry
- Logs get inconsistent due to Leader crashes
	- Leader forces Followers logs to duplicate its own 
	- Maintains a `nextIndex` for each Follower
	- Leader decrements `nextIndex` and sends `AppendEntries RPC` until not rejected by Follower
- Safety
	- Election restriction
- Follower & Candidate crashes
	- Raft RPCs are idempotent, so indefinite retrys do not harm
- Timing & Availability
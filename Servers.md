# Load Balancing
- Round robin: 
  - distribute requests to each replica in turn.
- Least loaded: 
  - maintain a count of outstanding requests to each replica, and distribute traffic to replicas with the smallest number of outstanding requests.
- Peak EWMA: 
  - maintain a moving average of each replica’s round-trip time, weighted by the number of outstanding requests, and distribute traffic to replicas where that cost function is smallest.
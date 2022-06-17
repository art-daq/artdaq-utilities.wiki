# Artdaq Builtin Metric Inventory

Notes: %{RANK} will be replaced with appropriate ranks. Some plugins may
perform transformations on these names, for example, graphite_metric
replaces spaces with underscores.

## artdaq_utilities

| Name                | Level | Units   | Mode(s)           | Source Class  | Notes                                                                                    |
|---------------------|-------|---------|-------------------|---------------|------------------------------------------------------------------------------------------|
| Metric Calls        | 4     | metrics | AccumulateAndRate | MetricManager | Tracks the number of sendMetric calls since the last time the metric dispatch thread ran |
| Missed Metric Calls | 4     | metrics | AccumulateAndRate | MetricManager | Number of discarded sendMetric calls due to queue overflow                               |

## artdaq

| Name                                            | Level | Units            | Mode(s)    | Source Class                 | Notes                                                         |
|-------------------------------------------------|-------|------------------|------------|------------------------------|---------------------------------------------------------------|
| Fragment Count                                  | 1     | fragments        | LastPoint  | BoardReaderCore              |                                                               |
| Fragment Rate                                   | 1     | fragments/sec    | Average    | BoardReaderCore              |                                                               |
| Average Fragment Size                           | 2     | bytes/fragment   | Average    | BoardReaderCore              |                                                               |
| Data Rate                                       | 2     | bytes/sec        | Average    | BoardReaderCore              |                                                               |
| Avg Input Wait Time                             | 3     | seconds/fragment | Average    | BoardReaderCore              | Amount of time spent in CommandableFragmentGenerator::getNext |
| Avg BoardReader Sync Wait Time                  | 3     | seconds/fragment | Average    | BoardReaderCore              | Currently unused (always 0)                                   |
| Avg Output Wait Time                            | 3     | seconds/fragment | Average    | BoardReaderCore              | Amount of time spent in DataSenderManager::sendFragment       |
| Avg Frags Per Read                              | 4     | fragments/read   | Average    | BoardReaderCore              |                                                               |
| DAQ Transition Time                             | 4     | s                | Accumulate | Commandable                  | Records the amount of time spent in transitions               |
| Average Sender Acknowledgement Time             | 3     | seconds          | Average    | RoutingMasterCore            |                                                               |
| Avg Table Acknowledge Time                      | 3     | seconds          | Average    | RoutingMasterCore            |                                                               |
| Receiver Token Rate                             | 1     | updates/sec      | Average    | RoutingMasterCore            |                                                               |
| Table Update Rate                               | 1     | updates/sec      | Average    | RoutingMasterCore            |                                                               |
| Total Receiver Token Wait Time                  | 3     | seconds          | Average    | RoutingMasterCore            |                                                               |
| Receiver Token Count                            | 1     | updates          | LastPoint  | RoutingMasterCore            |                                                               |
| Table Update Count                              | 1     | updates          | LastPoint  | RoutingMasterCore            |                                                               |
| bytesRead                                       | 3     | B                | LastPoint  | SharedMemoryReader           |                                                               |
| Avg Input Wait Time                             | 3     | s                | Average    | SharedMemoryReader           |                                                               |
| Avg Processing Time                             | 2     | s                | Average    | SharedMemoryReader           |                                                               |
| Avg Read Time                                   | 3     | s                | Average    | SharedMemoryReader           |                                                               |
| queue%Used                                      | 5     | %                | LastPoint  | SharedMemoryReader           |                                                               |
| Data Receive Size From Rank %{RANK}             | 5     | B                | Accumulate | DataReceiverManager          |                                                               |
| Data Receive Time From Rank %{RANK}             | 5     | s                | Accumulate | DataReceiverManager          |                                                               |
| Header Receive Size From Rank %{RANK}           | 5     | B                | Accumulate | DataReceiverManager          |                                                               |
| Header Receive Time From Rank %{RANK}           | 5     | s                | Accumulate | DataReceiverManager          |                                                               |
| Total Receive Size From Rank %{RANK}            | 5     | B                | Accumulate | DataReceiverManager          |                                                               |
| Total Receive Time From Rank %{RANK})           | 5     | s                | Accumulate | DataReceiverManager          |                                                               |
| Total Shared Memory Wait Time From Rank %{RANK} | 3     | s                | Accumulate | DataReceiverManager          |                                                               |
| Avg Fragment Wait Time From Rank %{RANK}        | 3     | s                | Average    | DataReceiverManager          |                                                               |
| Avg Shared Memory Wait Time From Rank %{RANK}   | 3     | s                | Average    | DataReceiverManager          |                                                               |
| Data Receive Rate From Rank %{RANK}             | 5     | B/s              | Average    | DataReceiverManager          |                                                               |
| Header Receive Rate From Rank %{RANK}           | 5     | B/s              | Average    | DataReceiverManager          |                                                               |
| Total Receive Rate From Rank %{RANK}            | 5     | B/s              | Average    | DataReceiverManager          |                                                               |
| Data Receive Count From Rank %{RANK}            | 3     | fragments        | LastPoint  | DataReceiverManager          |                                                               |
| Data Send Size to Rank %{RANK}                  | 5     | B                | Accumulate | DataSenderManager            |                                                               |
| Data Send Time to Rank %{RANK}                  | 5     | s                | Accumulate | DataSenderManager            |                                                               |
| Data Send Rate to Rank %{RANK}                  | 5     | B/s              | Average    | DataSenderManager            |                                                               |
| Routing Wait Time                               | 2     | s                | Average    | DataSenderManager            |                                                               |
| Data Send Count to Rank %{RANK}                 | 3     | fragments        | LastPoint  | DataSenderManager            |                                                               |
| Routing Table Size                              | 2     | events           | LastPoint  | DataSenderManager            |                                                               |
| Request Response Time                           | 2     | seconds          | Average    | RequestReceiver              |                                                               |
| Average Event Size                              | 1     | Bytes            | Average    | SharedMemoryEventManager     |                                                               |
| Tokens sent                                     | 2     | Tokens           | LastPoint  | SharedMemoryEventManager     |                                                               |
| Events Released to art this run                 | 1     | Events           | LastPoint  | SharedMemoryEventManager     |                                                               |
| Incomplete Event Count                          | 1     | events           | LastPoint  | SharedMemoryEventManager     |                                                               |
| Incomplete Events Released to art this run      | 1     | Events           | LastPoint  | SharedMemoryEventManager     |                                                               |
| Pending Event Count                             | 1     | events           | LastPoint  | SharedMemoryEventManager     |                                                               |
| Run Number                                      | 1     | Run              | LastPoint  | SharedMemoryEventManager     |                                                               |
| Shared Memory Available %                       | 2     | %                | LastPoint  | SharedMemoryEventManager     |                                                               |
| Shared Memory Available Buffers                 | 2     | buffers          | LastPoint  | SharedMemoryEventManager     |                                                               |
| Shared Memory Full %                            | 2     | %                | LastPoint  | SharedMemoryEventManager     |                                                               |
| Shared Memory Full Buffers                      | 2     | buffers          | LastPoint  | SharedMemoryEventManager     |                                                               |
| Shared Memory Pending Buffers                   | 2     | buffers          | LastPoint  | SharedMemoryEventManager     |                                                               |
| Shared Memory Reading Buffers                   | 2     | buffers          | LastPoint  | SharedMemoryEventManager     |                                                               |
| Incomplete Event Rate                           | 3     | events/s         | Rate       | SharedMemoryEventManager     |                                                               |
| Event Rate                                      | 1     | Events/s         | Rate       | SharedMemoryEventManager     |                                                               |
| Input Fragment Rate                             | 1     | Fragments/s      | Rate       | SharedMemoryEventManager     |                                                               |
| Avg Data Acquisition Time                       | 3     | s                | Average    | CommandableFragmentGenerator |                                                               |
| Buffer Depth Bytes                              | 1     | bytes            | LastPoint  | CommandableFragmentGenerator |                                                               |
| Buffer Depth Fragments                          | 1     | fragments        | LastPoint  | CommandableFragmentGenerator |                                                               |
| Last Timestamp                                  | 1     | Ticks            | LastPoint  | CommandableFragmentGenerator |                                                               |

## artdaq_demo

| Name           | Level | Units  | Mode(s)   | Source Class           | Notes |
|----------------|-------|--------|-----------|------------------------|-------|
| Fragments Sent | 3     | Events | LastPoint | ToySimulator_generator |       |

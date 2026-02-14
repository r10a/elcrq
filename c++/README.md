# ELCRQ C++ Implementation (Recommended)

## Overview

C++ implementation of SCRQueue (Shared Concurrent Ring Queue) - a high-performance, lock-free, blocking-when-necessary concurrent queue with safe memory reclamation via hazard pointers.

![Three-process roundtrip scenario](../scenario-roundtrip.png)

This is the **recommended implementation** for production use.

## Features

- **Lock-free Operations**: Linearizable enqueue and dequeue
- **Event-Count Blocking**: Efficient CPU-friendly waiting when queue is empty
- **Hazard Pointers**: Safe memory reclamation without garbage collection
- **Shared Memory**: Inter-process communication via Boost.Interprocess
- **Modern C++**: Uses C++11 atomics and memory ordering semantics
- **Template-based**: Works with any pointer type

## Dependencies

- **C++11** or later
- **Boost** (Interprocess library)
- **CMake** 3.x+
- **Linux** (uses futex system calls)
- **x86-64** architecture (uses `cmpxchg16b` instruction)

### Installing Boost

```bash
# Ubuntu/Debian
sudo apt-get install libboost-all-dev

# Fedora/RHEL
sudo dnf install boost-devel

# macOS (Note: Linux futex required - won't work on macOS)
brew install boost
```

## File Structure

| File | Description |
|------|-------------|
| `SCRQueue.hpp` | Main queue interface with Event-Count integration |
| `LCRQueue.hpp` | Core LCRQ (Linked Concurrent Ring Queue) implementation |
| `EventCount.hpp` | Futex-based Event-Count for efficient blocking |
| `HazardPointers.hpp` | Safe memory reclamation mechanism |
| `Futex.hpp/cpp` | Linux futex system call wrapper |
| `Likely.hpp` | Branch prediction hints |
| `main.cpp` | Three-process roundtrip benchmark |
| `CMakeLists.txt` | CMake build configuration |

## API Reference

### SCRQueue Class

```cpp
template<typename T>
class SCRQueue {
public:
    // Constructor
    SCRQueue(fixed_managed_shared_memory *main_pool,
             fixed_managed_shared_memory *mem_pool,
             const int num_threads);
    
    // Destructor - cleans up resources
    ~SCRQueue();
    
    // Blocking enqueue - notifies waiters after enqueue
    void enqueue(T *item, const int tid);
    
    // Non-blocking enqueue - no waiter notification
    void spinEnqueue(T *item, const int tid);
    
    // Blocking dequeue - waits if queue is empty
    T* dequeue(const int tid);
    
    // Non-blocking dequeue with patience limit
    T* spinDequeue(const int tid);
};
```

### LCRQueue Class (Low-level)

```cpp
template<typename T>
class LCRQueue {
public:
    LCRQueue(fixed_managed_shared_memory *shm, int maxThreads = 128);
    ~LCRQueue();
    
    void enqueue(T* item, const int tid);
    T* dequeue(const int tid);
    
    std::string className();  // Returns "LCRQueue"
};
```

### EventCount Class

```cpp
class EventCount {
public:
    EventCount() noexcept;
    
    class Key { /* opaque key type */ };
    
    // Notification
    void notify() noexcept;      // Wake one waiter
    void notifyAll() noexcept;   // Wake all waiters
    
    // Waiting protocol
    Key prepareWait() noexcept;  // Register intent to wait
    void cancelWait() noexcept;  // Cancel waiting
    void wait(Key key) noexcept; // Block until notified
    
    // Timed waiting
    template<class Clock, class Duration>
    void waitUntil(Key key, std::chrono::time_point<Clock, Duration> deadline) noexcept;
    
    // Condition-based waiting
    template<class Condition>
    void await(Condition condition);
};
```

### HazardPointers Class

```cpp
template<typename T>
class HazardPointers {
public:
    HazardPointers(fixed_managed_shared_memory *shm, 
                   int numHazards, 
                   int numThreads);
    
    // Protect a pointer from reclamation
    T* protectPtr(int hazardIndex, T* ptr, int tid);
    
    // Clear hazard pointers for thread
    void clear(int tid);
    
    // Mark pointer for retirement
    void retire(T* ptr, int tid);
};
```

## Configuration

### Build-time Configuration (`main.cpp`)

```cpp
#define NUM_THREAD 8    // Threads per process (total = 3 * NUM_THREAD)
```

### Queue Configuration (`LCRQueue.hpp`)

```cpp
static const int RING_POW = 10;              // Ring size = 2^10 = 1024 elements
static const int MAX_THREADS = 128;          // Maximum concurrent threads
```

### SCRQueue Configuration (`SCRQueue.hpp`)

```cpp
const int MAX_PATIENCE = 1000;  // Spin attempts before blocking
```

## Build Instructions

```bash
# Clone repository
git clone https://github.com/r10a/elcrq
cd elcrq/c++

# Build
cmake .
make

# Run benchmark
./main
```

## Hardware Requirements

The default benchmark configuration requires:
- **Minimum 24 CPU cores** (8 threads × 3 processes)
- Linux x86-64 system

To run on systems with fewer cores, reduce `NUM_THREAD` in `main.cpp`.

## Usage Example

### Basic Usage

```cpp
#include <boost/interprocess/managed_shared_memory.hpp>
#include "SCRQueue.hpp"

using namespace boost::interprocess;

int main() {
    // Remove any existing shared memory
    shared_memory_object::remove("MyQueue");
    
    // Create shared memory segments
    managed_shared_memory segment(create_only, "MyQueue", 1024*1024);
    
    // Cast to fixed_managed_shared_memory
    auto* shm = reinterpret_cast<fixed_managed_shared_memory*>(&segment);
    
    // Create queue for 4 threads
    auto* queue = shm->construct<SCRQueue<int>>(anonymous_instance)(shm, shm, 4);
    
    // Allocate item in shared memory
    int* item = shm->construct<int>(anonymous_instance)(42);
    
    // Thread 0: Enqueue
    queue->enqueue(item, 0);
    
    // Thread 1: Dequeue (blocks if empty)
    int* result = queue->dequeue(1);
    
    // Cleanup
    shm->destroy_ptr(queue);
    shared_memory_object::remove("MyQueue");
    
    return 0;
}
```

### Multi-threaded Producer/Consumer

```cpp
#include <thread>
#include <vector>
#include "SCRQueue.hpp"

void producer(SCRQueue<int>* queue, fixed_managed_shared_memory* shm, int tid) {
    for (int i = 0; i < 1000; i++) {
        int* item = shm->construct<int>(anonymous_instance)(i);
        queue->enqueue(item, tid);
    }
}

void consumer(SCRQueue<int>* queue, int tid, std::atomic<int>& count) {
    while (count < 1000) {
        int* item = queue->dequeue(tid);
        if (item != nullptr) {
            // Process item
            count++;
        }
    }
}

int main() {
    // Setup shared memory and queue...
    
    std::atomic<int> count{0};
    std::vector<std::thread> threads;
    
    // Start producers (tids 0-3)
    for (int i = 0; i < 4; i++) {
        threads.emplace_back(producer, queue, shm, i);
    }
    
    // Start consumers (tids 4-7)
    for (int i = 4; i < 8; i++) {
        threads.emplace_back(consumer, queue, i, std::ref(count));
    }
    
    for (auto& t : threads) {
        t.join();
    }
    
    return 0;
}
```

### Inter-process Communication

```cpp
// Process 1: Creator
int main() {
    shared_memory_object::remove("IPC_Queue");
    managed_shared_memory segment(create_only, "IPC_Queue", 10*1024*1024);
    auto* shm = reinterpret_cast<fixed_managed_shared_memory*>(&segment);
    
    // Create queue
    auto* queue = shm->construct<SCRQueue<int>>("queue")(shm, shm, 16);
    
    // Signal readiness and wait...
}

// Process 2: User
int main() {
    managed_shared_memory segment(open_only, "IPC_Queue");
    auto* shm = reinterpret_cast<fixed_managed_shared_memory*>(&segment);
    
    // Find existing queue
    auto* queue = shm->find<SCRQueue<int>>("queue").first;
    
    // Use queue...
    queue->enqueue(item, tid);
}
```

## Algorithm Details

### LCRQ Structure

```
LCRQueue
├── head ─────────┐
├── tail ─────────┼─────────┐
└── hp (hazards)  │         │
                  ▼         ▼
              ┌──────┐  ┌──────┐  ┌──────┐
              │ Node │──│ Node │──│ Node │──▶ NULL
              └──────┘  └──────┘  └──────┘
                  │
                  ▼
              ┌─────────────────────────┐
              │ Cell[0] Cell[1] ... [N] │
              └─────────────────────────┘
```

### Enqueue Operation

1. Protect tail with hazard pointer
2. Help advance tail if needed
3. Fetch-and-add tail ticket
4. If ring closed, create new node
5. CAS item into cell with matching index

### Dequeue Operation

1. Protect head with hazard pointer
2. Fetch-and-add head ticket
3. Spin to find matching cell
4. CAS to extract value
5. If ring empty, advance to next node
6. Retire old nodes via hazard pointers

### Memory Safety

The hazard pointer scheme ensures:
- No use-after-free on ring nodes
- Lock-free memory reclamation
- Bounded memory usage

## Performance Characteristics

| Aspect | Complexity |
|--------|------------|
| Enqueue | O(1) amortized |
| Dequeue | O(1) amortized |
| Space per operation | O(1) |
| Memory reclamation | Lock-free |

### Throughput Factors

- Number of threads
- Cache line contention
- Ring size (larger = fewer allocations)
- Memory allocation speed

## Troubleshooting

### Common Issues

1. **Segmentation fault on startup**
   - Ensure shared memory is large enough
   - Check that previous shared memory is removed

2. **Deadlock in dequeue**
   - Ensure producers call `notify()` after enqueue
   - Check thread IDs are unique and valid

3. **Poor performance**
   - Increase ring size (`RING_POW`)
   - Ensure threads are pinned to different cores
   - Check for false sharing in your data

### Debug Tips

```cpp
// Enable in LCRQueue.hpp for debugging
// #define RING_STATS  // Collect closure statistics
```

## Known Limitations

1. **x86-64 only**: Uses `cmpxchg16b` instruction
2. **Linux only**: Depends on futex system calls
3. **Fixed thread count**: Must know max threads at construction
4. **No resize**: Ring size is fixed at compile time

## References

1. Morrison, A., & Afek, Y. (2013). *Fast concurrent queues for x86 processors*. PPoPP '13.
2. Michael, M. M. (2004). *Hazard pointers: Safe memory reclamation for lock-free objects*.
3. [Boost.Interprocess Documentation](https://www.boost.org/doc/libs/1_63_0/doc/html/interprocess.html)

## License

BSD 3-Clause License - See source files for full copyright notice.

---

*Work in progress - contributions welcome!*

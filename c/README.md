# ELCRQ C Implementation

> ⚠️ **Note**: This C implementation uses an experimental shared memory allocator that may be unstable. **The C++ implementation is recommended for production use.**

## Overview

C implementation of ELCRQ (Event-count LCRQ) - a high-performance, lock-free, blocking-when-necessary concurrent queue.

![Three-process roundtrip scenario](../scenario-roundtrip.png)

## Features

- Lock-free enqueue and dequeue operations
- Event-Count based blocking when queue is empty
- Shared memory support for inter-process communication
- Configurable ring buffer size

## Dependencies

- Linux (uses futex system calls)
- x86-64 architecture (uses `cmpxchg16b` instruction)
- CMake 3.x+
- pthreads

### Third-party Components

- **shm_malloc**: Shared memory allocator from [ChrisDodd/shm_malloc](https://github.com/ChrisDodd/shm_malloc)

## File Structure

| File | Description |
|------|-------------|
| `ELCRQ.h` | Main queue implementation with all data structures and operations |
| `EventCount.h` | Futex-based Event-Count for efficient blocking |
| `primitives.h` | Low-level atomic operation primitives (CAS, FAA, etc.) |
| `malloc.c/h` | Shared memory allocator |
| `main.c` | Three-process roundtrip benchmark |
| `CMakeLists.txt` | CMake build configuration |

## API Reference

### Data Structures

```c
// Queue element type (configurable)
#define Object uint64_t

// Main queue structure
typedef struct ELCRQ {
    RingQueue *head;
    RingQueue *tail;
    EventCount ec;
} ELCRQ;
```

### Functions

#### `void init_queue(ELCRQ* q)`
Initialize a new queue. Must be called before any other operations.

#### `void enqueue(Object arg, int pid, ELCRQ* q)`
Enqueue an element with blocking notification. Wakes waiting threads after successful enqueue.

**Parameters:**
- `arg`: Element to enqueue
- `pid`: Thread/process ID (for hazard pointer management)
- `q`: Pointer to the queue

#### `Object dequeue(int pid, ELCRQ* q)`
Dequeue an element. Blocks if queue is empty until an element is available.

**Parameters:**
- `pid`: Thread/process ID
- `q`: Pointer to the queue

**Returns:** Dequeued element

#### `void spinEnqueue(Object arg, int pid, ELCRQ* q)`
Non-blocking enqueue. Does not wake waiting threads.

#### `Object spinDequeue(int pid, ELCRQ* q)`
Non-blocking dequeue with patience limit. Returns `EMPTY` if queue remains empty after `MAX_PATIENCE` attempts.

### Event-Count Functions

```c
void initEventCount(EventCount* ec);
Key prepareWait(EventCount* ec);
void await(EventCount* ec, Key key);
void cancelWait(EventCount* ec);
void notify(EventCount* ec);
void notifyAll(EventCount* ec);
```

## Configuration

### Build-time Configuration (`main.c`)

| Define | Default | Description |
|--------|---------|-------------|
| `NUM_THREAD` | 6 | Number of threads per process |
| `NUM_ITERS` | 10 | Number of benchmark iterations |
| `NUM_RUNS` | 100 | Elements per iteration |
| `SHM_FILE` | "/shm" | Shared memory file path |

### Queue Configuration (`ELCRQ.h`)

| Define | Default | Description |
|--------|---------|-------------|
| `RING_POW` | 17 | Ring size = 2^RING_POW (131,072 elements) |
| `MAX_PATIENCE` | 1000 | Spin attempts before blocking in spinDequeue |
| `Object` | `uint64_t` | Type of queue elements |
| `RING_STATS` | undefined | Define to enable statistics collection |
| `HAVE_HPTRS` | undefined | Define to enable hazard pointer integration |
| `PSHARED` | undefined | Define for process-shared futex operations |

## Build Instructions

```bash
# Clone repository
git clone https://github.com/r10a/elcrq
cd elcrq/c

# Build
cmake .
make

# Run benchmark
./c
```

## Hardware Requirements

The default benchmark configuration requires:
- **Minimum 18 CPU cores** (6 threads × 3 processes)
- Linux x86-64 system

To run on systems with fewer cores, reduce `NUM_THREAD` in `main.c`.

## Usage Example

```c
#include "ELCRQ.h"

// Initialize shared memory
void *mem = shm_init(SHM_SIZE);

// Create and initialize queue
ELCRQ *queue = (ELCRQ*)shm_malloc(sizeof(ELCRQ));
init_queue(queue);

// Producer thread
void* producer(void* arg) {
    int tid = *(int*)arg;
    for (int i = 0; i < 100; i++) {
        enqueue(i, tid, queue);
    }
    return NULL;
}

// Consumer thread (blocks when empty)
void* consumer(void* arg) {
    int tid = *(int*)arg;
    for (int i = 0; i < 100; i++) {
        Object item = dequeue(tid, queue);
        // process item...
    }
    return NULL;
}
```

## Algorithm Details

### Ring Queue Operation

1. **Enqueue**: 
   - Fetch-and-add tail pointer
   - CAS element into cell with matching index
   - If ring is full, allocate new ring and link it

2. **Dequeue**:
   - Fetch-and-add head pointer
   - Read cell and verify index matches
   - CAS to extract value and update index
   - If ring is empty and there's a next ring, advance head

### Event-Count Integration

```c
Object dequeue(int pid, ELCRQ* q) {
    Object element = deq(pid, q->head);
    if (element == EMPTY) {
        while (1) {
            Key key = prepareWait(&q->ec);
            if ((element = deq(pid, q->head)) == EMPTY) {
                await(&q->ec, key);  // Block until notify()
            } else {
                cancelWait(&q->ec);
                break;
            }
        }
    }
    return element;
}
```

## Known Limitations

1. **Unstable shared memory allocator**: The `shm_malloc` library may have stability issues
2. **x86-64 only**: Uses architecture-specific atomic operations
3. **Linux only**: Depends on futex system calls
4. **No memory reclamation**: Unlike C++ version, does not include hazard pointers

## License

BSD 3-Clause License - See source files for full copyright notice.

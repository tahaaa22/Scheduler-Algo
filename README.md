# Process Scheduler Simulation (C++ OOP)

Object-oriented C++ discrete-time simulator modeling multiprocessor OS process scheduling, custom data structures (linked lists, queues, priority queues, binary search trees), process migration/stealing, and runtime performance statistics.

## Implemented Scheduling Algorithms

- **FCFS:** First Come First Serve (`FCFS.h` / `FCFS.cpp`)
- **SJF:** Shortest Job First (`SJF.h` / `SJF.cpp`)
- **RR:** Round Robin (`RR.h` / `RR.cpp`)
- **EDF:** Earliest Deadline First (`EDF.h` / `EDF.cpp`)

## Process States & Simulation Features

Models six process states (`New`, `Ready`, `Run`, `Block`, `Terminated`, `Orphan`) alongside processor migration, work stealing, and termination signal handling. Outputs per-run scheduling and utilization statistics for algorithm comparison.

## Screenshots

![Scheduler simulation output 1](https://github.com/tahaaa22/Scheduler-Algo/assets/128100857/7182abfb-95c6-4a55-a148-a8ed065b7ac8)
![Scheduler simulation output 2](https://github.com/tahaaa22/Scheduler-Algo/assets/128100857/d606b21b-aa2b-43b5-911b-f360adf4d9c4)

## Build & Run

Open `8-11_T03_Code/Ph1.sln` in Visual Studio on Windows, or compile directly with `g++`:

```bash
git clone https://github.com/tahaaa22/Scheduler-Algo.git
cd Scheduler-Algo/8-11_T03_Code/Project1
g++ -std=c++17 *.cpp -o scheduler_sim
./scheduler_sim
```

See [8-11_T03.pdf](8-11_T03.pdf) for the accompanying technical design report.

## Author & License

- [Ahmed Wis](https://github.com/tahaaa22)
- Released under the [MIT License](LICENSE).

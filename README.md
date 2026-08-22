# CPU Scheduling Lab

CPU Scheduling Lab is an interactive React application for learning and comparing operating-system CPU scheduling algorithms. It simulates process execution step by step and presents the results through CPU state views, ready queues, Gantt charts, event logs, code views, and performance metrics.

## Features

- Simulate FCFS, SJF, SRTF, non-preemptive Priority, preemptive Priority, and Round Robin scheduling
- Configure arrival time, burst time, priority, and Round Robin time quantum
- Choose whether smaller or larger priority values represent higher priority
- Play, pause, step through, restart, and seek within a simulation
- View waiting time, turnaround time, response time, CPU utilization, throughput, and context switches
- Compare all supported algorithms against the same process dataset
- Load example data, generate random processes, and import or export process datasets as JSON
- Switch between light and dark themes

## Requirements

- Node.js 18 or later
- npm

## Run Locally

From this project folder:

```bash
npm install
npm run dev
```

Open the URL shown by Vite, normally:

```text
http://localhost:3000/
```

If port 3000 is already in use, Vite automatically selects the next available port, such as `http://localhost:3001/`.

## Available Commands

```bash
npm run dev      # Start the Vite development server
npm run build    # Create a production build in dist/
npm run preview  # Preview the production build locally
npm run lint     # Run the TypeScript compiler without emitting files
```

## Project Structure

```text
src/
  algorithms/     Algorithm code snippets used by the code viewer
  components/     Navigation, simulation, comparison, analytics, and code UI
  pages/          Dashboard, simulation, learning, code, and information views
  types/          Shared TypeScript models
  utils/          Simulation engine, calculations, validation, and example data
```

## Using the Simulator

1. Open **Simulation Lab** from the navigation sidebar.
2. Add or edit processes in the process table, or load the example dataset.
3. Select a scheduling algorithm and adjust its settings.
4. Use the playback controls to inspect each scheduling decision.
5. Review the Gantt chart, event log, process states, and calculated metrics.
6. Open **Algorithm Battle** to compare the algorithms using the same dataset.

The simulation engine is implemented locally and does not require an API key or external service.

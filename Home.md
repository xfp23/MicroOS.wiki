好的，我帮你直接写一整套 **MicroOS Wiki Markdown 文件**，包括首页、快速开始、API 文档、示例、设计原则和 FAQ，你只要把这些 `.md` 文件复制到 GitHub Wiki 里就行。

---

## 📂 **MicroOS Wiki 文件列表**

* `Home.md`
* `Getting-Started.md`
* `API-Reference.md`
* `Examples.md`
* `Design-Principles.md`
* `FAQ.md`

---

### 📌 **Home.md**

```markdown
# Welcome to the MicroOS Wiki!

**MicroOS** is a lightweight cooperative scheduler for embedded systems.
It is designed for MCUs with limited resources and offers:

✅ Static task management (no dynamic allocation)  
✅ Non-blocking OS-style delays  
✅ Suspend / Resume / Delete control  
✅ Fully cooperative, no preemption  
✅ Zero-heap design for stability  

---

## 📖 Quick Links
- 👉 [Getting Started](./Getting-Started)
- 👉 [API Reference](./API-Reference)
- 👉 [Examples](./Examples)
- 👉 [Design Principles](./Design-Principles)
- 👉 [FAQ](./FAQ)

---
```

---

### 📌 **Getting-Started.md**

````markdown
# Getting Started

## Installation
Clone the repository and add `MicroOS.c` and `MicroOS.h` to your project:
```bash
git clone https://github.com/yourname/MicroOS.git
````

## Basic Setup

1️⃣ Call `MicroOS_Init()` in `main()`
2️⃣ Use `MicroOS_AddTask()` to register tasks
3️⃣ Call `MicroOS_TickHandler()` inside a 1ms timer interrupt
4️⃣ Call `MicroOS_StartScheduler()` to start task scheduling

### Example

```c
void Task_LED(void *param) {
    toggle_led();
}

int main(void) {
    MicroOS_Init();
    MicroOS_AddTask(0, Task_LED, NULL, OS_MS_TICKS(100));
    MicroOS_StartScheduler();
}
```

### Tick Handler

```c
void SysTick_Handler(void) {
    MicroOS_TickHandler();  // Must be called every 1ms
}
```

````

---

### 📌 **API-Reference.md**

```markdown
# API Reference

## Core Functions
- `MicroOS_Init()`
- `MicroOS_StartScheduler()`
- `MicroOS_TickHandler()`

## Task Management
- `MicroOS_AddTask(id, func, userdata, period)`
- `MicroOS_SuspendTask(id)`
- `MicroOS_ResumeTask(id)`
- `MicroOS_DeleteTask(id)`

## Delay API
- `MicroOS_OSdelay(id, ticks)`
- `MicroOS_OSdelayDone(id)`
- `MicroOS_OSdelayRemove(id)`

## Sleep API
- `MicroOS_SleepTask(id, ticks)`

## Macros
- `OS_TICKS_MS(ticks)`  → Convert ticks to milliseconds
- `OS_MS_TICKS(ms)`     → Convert milliseconds to ticks

### Configuration
- `MICROOS_TASK_NUM` → Max number of concurrent tasks (default: 64)
- `OS_DELAY_TASKSIZE` → OSdelay pool size (default: 32)
- `MICROOS_FREQ` → Tick frequency (default: 1000 Hz, user must set based on timer)
````

---

### 📌 **Examples.md**

````markdown
# Examples

## 1️⃣ Basic LED Blink
```c
void Task_LED(void *param) {
    toggle_led();
}

int main(void) {
    MicroOS_Init();
    MicroOS_AddTask(0, Task_LED, NULL, OS_MS_TICKS(100));
    MicroOS_StartScheduler();
}
````

## 2️⃣ Using OSdelay

```c
void Task_Sensor(void *param) {
    static bool waiting = false;

    if (!waiting) {
        MicroOS_OSdelay(1, OS_MS_TICKS(500));
        waiting = true;
    }

    if (MicroOS_OSdelayDone(1)) {
        read_sensor();
        MicroOS_OSdelayRemove(1);
        waiting = false;
    }
}
```

## 3️⃣ Sleep a Task

```c
void Task_UART(void *param) {
    send_data();
    MicroOS_SleepTask(2, OS_MS_TICKS(1000));  // Sleep for 1 second
}
```

````

---

### 📌 **Design-Principles.md**

```markdown
# Design Principles

1️⃣ **Static allocation only**  
   - All task control blocks are preallocated  
   - No heap usage → stable for embedded MCUs

2️⃣ **Cooperative multitasking**  
   - Single stack shared by all tasks  
   - No preemption → low overhead  

3️⃣ **Tick-based timing**  
   - Uses a global `TickCount` incremented by `MicroOS_TickHandler()`  
   - Default tick = 1ms (configurable by `MICROOS_FREQ`)  

4️⃣ **Lightweight OSdelay**  
   - Non-blocking delay system using a static task pool  
   - Avoids heap fragmentation by linked-list reuse  

5️⃣ **Minimal API, easy to learn**  
   - Focus on simplicity  
   - Suitable for small bare-metal projects  
````

---

### 📌 **FAQ.md**

```markdown
# FAQ

### Q: Is MicroOS a full RTOS?
A: No. It’s a lightweight cooperative scheduler.

### Q: Does it support preemption?
A: No. All tasks run on the same stack cooperatively.

### Q: Can I use it on Cortex-M0/M3/M4?
A: Yes. It’s fully portable to any MCU with a C compiler.

### Q: Does it use dynamic memory?
A: No. All structures are statically allocated.

### Q: What is `MICROOS_FREQ`?
A: It’s the tick frequency in Hz. Default = 1000 (1ms tick). You must set it according to your hardware timer.
```
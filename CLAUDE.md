# TaskFlow — Project Guide for Claude

## What this project is
A personal task tracker app for Android. Single-file HTML/JS/CSS web app wrapped in a native Android WebView.
No backend, no internet required. All data in localStorage (via Android WebView DOM storage).

## Project structure
```
TaskFlow/
├── index.html          ← The entire web app (HTML + CSS + JS, all inline)
├── manifest.json       ← PWA manifest
├── sw.js               ← Service worker (offline caching)
├── icon-192.png        ← App icon 192x192
├── icon-512.png        ← App icon 512x512
├── app-debug.apk       ← Latest built APK (send to phone)
├── android/            ← Android Studio project (wraps index.html in WebView)
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradle/wrapper/gradle-wrapper.properties
│   └── app/
│       ├── build.gradle
│       └── src/main/
│           ├── AndroidManifest.xml
│           ├── assets/index.html   ← copy of root index.html (must stay in sync)
│           ├── java/com/taskflow/app/MainActivity.java
│           └── res/values/styles.xml
└── CLAUDE.md
```

## How to rebuild the APK after editing index.html
```bash
cp ~/Documents/VibeCode/TaskFlow/index.html ~/Documents/VibeCode/TaskFlow/android/app/src/main/assets/index.html
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export ANDROID_HOME=~/Android/Sdk
export PATH=$JAVA_HOME/bin:$PATH:~/gradle/gradle-8.4/bin
cd ~/Documents/VibeCode/TaskFlow/android
gradle assembleDebug
cp ~/Documents/VibeCode/TaskFlow/android/app/build/outputs/apk/debug/app-debug.apk ~/Documents/VibeCode/TaskFlow/app-debug.apk
```
IMPORTANT: Java 17 only — Java 25 breaks Gradle 8.4.

## Data model (localStorage key: `taskflow_tasks`)

### Task object
```json
{
  "id": "unique_id",
  "title": "Buy groceries",
  "description": "Optional notes",
  "area": "personal",
  "priority": "high",
  "status": "todo",
  "dueDate": "2026-03-25",
  "recurrence": "none",
  "subtasks": [{ "id": "uid", "title": "Milk", "done": false }],
  "createdAt": "2026-03-23",
  "completedAt": null
}
```

### Fields
- `area`: work | personal | health | family | finance | learning | social
- `priority`: high | medium | low
- `status`: todo | inprogress | done
- `recurrence`: none | daily | weekly | monthly

## Key constants/functions in index.html
- `AREAS` — 7 life areas with emoji and color
- `PRIORITIES` — high/medium/low with colors
- `STATUSES` — todo/inprogress/done
- `taskOnDate(task, dateStr)` — returns true if a task appears on a given date (handles recurrence)
- `renderDashboard()` — stats, today tasks, life balance bars, upcoming
- `renderTasks()` — all tasks with area/status/priority filters
- `renderWeekly()` — Mon–Sun grid with week navigation
- `renderMonthly()` — calendar grid with day panel
- `taskCardHtml(task)` — renders a task card with subtasks expand
- `openModal() / openEditModal(id)` — add/edit task modal
- `submitTask()` — saves new or updated task

## Features
- 7 life areas (Work, Personal, Health, Family, Finance, Learning, Social) — colored
- Priority levels (High=red, Medium=yellow, Low=green) — left border on task cards
- Status: Todo / In Progress / Done
- Due dates with smart labels (Today, Tomorrow, day name)
- Recurrence: Daily, Weekly (same weekday), Monthly (same day-of-month)
- Subtasks with progress bar; auto-complete task when all subtasks done
- Dashboard: stats, today's tasks, life balance bars, upcoming deadlines
- Weekly view: Mon–Sun grid, navigable, recurring tasks shown
- Monthly view: calendar with colored dots, tap day for task list
- Filters on All Tasks: by area, status, priority
- Export JSON backup, clear all data

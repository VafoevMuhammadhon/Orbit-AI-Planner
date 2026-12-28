# Orbit

A personal planner that runs entirely in your browser. Tasks, projects, a calendar, timers, goals and a weather forecast live in one HTML file. There is no build step, no framework, and no account.

## Features

- **Overview:** today's focus, priority progress, active projects, a focus timer and a weather card.
- **My tasks:** filter by project, priority and tag, sort by due date, and drag tasks into your own order. Tasks support subtasks, tags, notes and repeating schedules.
- **Projects:** a quick look at progress for each project.
- **Calendar:** a month view where you can drag a task onto a day to reschedule it. Each day in the next 7 days shows a small weather icon and the day's high.
- **Clocks:** six editable clocks. Each one can be a timer, a stopwatch, a countdown to a date, or a world clock.
- **Productivity:** completions, streaks and focus time over the last 7 days.
- **Goals:** small, steady actions that build into habits.
- **Weather:** a 7-day forecast for any city you search for.
  - Save up to 6 cities and switch between them.
  - Add your current location with one click.
  - The days show how many open tasks you have due, so you can plan around the forecast.
- **Rain alerts:** open tasks due on rainy days (50% or higher chance of rain, or a rain, snow or storm forecast) appear under "Rain ahead" in the bell panel for the next 3 days. If notifications are enabled, you get at most one browser notification a day, after 8 AM, when rain meets a task due that day.
- **Light and dark themes**, a backup banner that reminds you to export your data, and automatic local backups.

## Getting started

1. Download `orbit-planner.html`.
2. Open it in Chrome, Edge, Firefox or Safari. You can double-click it. No server or install is needed.

Weather needs an internet connection and must be opened as a real file or page. Some editor and chat previews block outside requests, which makes the weather fail to load.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `N` | New task |
| `/` or `Ctrl` + `K` | Search |
| `1` to `8` | Overview, tasks, projects, calendar, clocks, productivity, goals, weather |
| `F` | Start or pause the focus timer |
| `T` | Switch light / dark theme |
| `?` | Show the shortcut list |
| `Esc` | Close a dialog or panel |

## Your data

Everything is stored in your browser's `localStorage` and never leaves your device, except the weather requests described below. Nothing is synced between devices or browsers.

| Key | What it holds |
| --- | --- |
| `orbit-planner-v3` | Main planner data: tasks, projects, goals, profile, settings, theme and clocks |
| `orbit-planner-v3-backups` | Up to 5 recent automatic local backups of tasks, projects, goals and profile |
| `orbit-planner-v3-unreadable` | First preserved copy of planner data if the main saved value cannot be read |
| `orbit-theme` | Theme choice |
| `orbit-lang` | Language choice |
| `orbit-weather-v2` | Saved cities, cached forecasts, last rain notification day |

Automatic backups are stored separately from your main planner data. They are created when planner data changes, with at least 30 minutes between automatic copies. They are kept in the same browser storage, so clearing browser site data deletes them too. Automatic backups are not cloud-synced and do not replace manual exports.

Use **Settings > Export backup** now and then, and **Import backup** to restore it. An exported file is also how you move your data to another browser.

Because storage is per browser and per location, the same file opened from a different place (a chat preview, a different folder, or a web server) starts with its own empty data.

## Weather and privacy

Weather uses [Open-Meteo](https://open-meteo.com), which needs no API key.

- The forecast request sends only the latitude and longitude of the selected city.
- City search sends the text you type to Open-Meteo's geocoding service.
- "Use my location" asks the browser for your position only when you click it.
- Forecasts are cached for 30 minutes, and older data is shown if you go offline.

## Notifications

Reminders use the browser's Notification API. They work while Orbit is open in a tab, including a background tab. Alerts and timer sounds do not fire after you close the tab.

Notifications while the app is closed would need a service worker and a small push backend, which this version does not include. Service workers also require the app to be served over `https://` or `localhost`.

## Customizing

Orbit is plain HTML, CSS and JavaScript in a single file, in this order: styles, markup, then scripts.

- **Colors and themes:** CSS variables on `:root` and `[data-theme]`, such as `--accent`, `--surface` and `--border`.
- **Views:** the `VIEWS` and `VIEW_ORDER` lists at the top of the rendering section, plus one `<section class="panel" id="panel-...">` per view.
- **Weather:** a self-contained block near the end of the script, starting with the comment "Weather (Open-Meteo...)".

## Credits

Weather data by [Open-Meteo](https://open-meteo.com) (CC BY 4.0).

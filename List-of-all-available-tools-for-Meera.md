# Meera Tools Reference

## Summary

| # | Tool | Category | Description |
|---|---|---|---|
| 1 | `ping` | Utility | No-op connectivity check |

### Volume
| # | Tool | Description |
|---|---|---|
| 2 | `volume_get` | Read current volume |
| 3 | `volume_set_percent` | Set to 0-100% |
| 4 | `volume_mute_toggle` | Mute/unmute/toggle |
| 5 | `volume_adjust` | Increase/decrease by % |

### Brightness
| # | Tool | Description |
|---|---|---|
| 6 | `brightness_get` | Read current brightness |
| 7 | `brightness_set` | Set absolute value or adjust up/down |

### Wi-Fi
| # | Tool | Description |
|---|---|---|
| 8 | `wifi_list_networks` | List visible SSIDs |
| 9 | `wifi_status` | Show connection state |
| 10 | `wifi_toggle` | Turn on/off |

### System
| # | Tool | Description |
|---|---|---|
| 11 | `system_info` | Uptime, CPU temp, load average |
| 12 | `disk_space` | Disk usage via `df` |
| 13 | `network_info` | IP addresses, interfaces, link speed |
| 14 | `datetime_query` | Current date/time in any timezone |

### File
| # | Tool | Description |
|---|---|---|
| 15 | `file_list_dir` | List directory contents |
| 16 | `file_search_name` | Search files by name/pattern |
| 17 | `disk_usage_top` | Show largest files/directories |
| 18 | `file_find_and_open` | Find and open a file |

### Process
| # | Tool | Description |
|---|---|---|
| 19 | `process_list` | List running processes |
| 20 | `process_kill_by_name` | Kill by process name with signal |
| 21 | `process_high_usage` | Find high CPU/memory processes |
| 22 | `process_check_running` | Check if a process is running |

### Package
| # | Tool | Description |
|---|---|---|
| 23 | `packages_list_updates` | List pending OS updates |
| 24 | `flatpak_list` | List installed Flatpaks |

### Scheduler
| # | Tool | Description |
|---|---|---|
| 25 | `reminder_list` | List pending reminders |
| 26 | `reminder_set` | Set a timed reminder |
| 27 | `reminder_delete` | Delete a reminder |
| 28 | `gnome_calendar_event_add` | Add event to GNOME Calendar |

### Screenshot
| # | Tool | Description |
|---|---|---|
| 29 | `screenshot_save` | Capture and save screenshot |

### Weather
| # | Tool | Description |
|---|---|---|
| 30 | `weather_query` | Current weather for a city |

### GNOME Settings
| # | Tool | Description |
|---|---|---|
| 31 | `night_light_set` | Toggle Night Light on/off |
| 32 | `night_light_status` | Check Night Light state |
| 33 | `color_scheme_set` | Switch dark/light mode |
| 34 | `color_scheme_status` | Check current color scheme |
| 35 | `dnd_set` | Toggle Do Not Disturb |
| 36 | `dnd_status` | Check Do Not Disturb state |
| 37 | `gnome_titlebar_button_layout_set` | Rearrange titlebar buttons |
| 38 | `gnome_alt_tab_switch_windows_mode` | Traditional vs grouped Alt+Tab |

**Total: 38 tools across 12 categories.**
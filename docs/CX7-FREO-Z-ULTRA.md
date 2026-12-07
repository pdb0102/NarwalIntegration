# What one Freo Z Ultra showed

> **Scope.** One robot: a Narwal Freo Z Ultra (hardware CX7, product key `hEA7OEshlx`, firmware
> v01.13.11.02), one account in the US region, the official iOS app (2.10.90 on 2026-11-16, 2.11.90
> from 2026-11-17. Recorded between 2026-11-13 and 2026-12-07 on Narwal's cloud MQTT broker (a
> read-only listener), on the robot's local WebSocket (port 9002) and, on two days, from the app's
> web traffic. Nothing here was tested on another model or firmware. It is what this unit did, not
> a specification. (@pdb0102)

[PROTOCOL.md](PROTOCOL.md) describes the protocol for all models. This file holds what one CX7 adds
to that picture, kept apart so that the main document stays general; "PROTOCOL.md §7" and the like
point there. The raw bytes behind the statements are in
[CAPTURES-CX7-2026-11.md](CAPTURES-CX7-2026-11.md). Settings, the map and the app's web calls have
files of their own: [SETTINGS.md](SETTINGS.md), [MAP-FORMAT.md](MAP-FORMAT.md) and
[CLOUD-API.md](CLOUD-API.md).

**How this file is laid out.** [Part 1](#part-1-established) holds what this unit showed. Where it
is not plain from the text how a reading was reached, a "How sure" column or a note says so:
*tested* (the cause was switched by itself and the effect seen), *confirmed* (an action in the app
or a command sent, captured with what it sent, did or showed; or the same values found in two
independent sources), *matched* by value, timing, position or order (seen together; nobody isolated
it). Counts are taken from all the recordings, with overlapping recordings counted once. Where
something inside a reading is not known, Part 1 says so on the spot, and
[Part 2](#part-2-open-questions) collects those points. Readings that were only guesses have been
left out.

**About the recordings.** On 2026-11-16 and 2026-11-17 a second client of the same account was on
the broker besides the app; it sends its own keep-alive every 50 s and sent nothing else while it
was the only client. On 2026-11-13 a client with the same rhythm sent three keep-alives, from
09:26:00 to 09:27:40. The broker's envelope does not name the sender, so a read attributed to "the
app" may in places be that client's. Commands and settings changes were timed against actions in
the app that the owner noted; where one was not, the text says so. What the app sent went over the
cloud path; the few messages sent by us over port 9002 are marked.

## Part 1. Established

### 1. Reading and listening

**Reads.** The reads the app sends came back as
`{1: 1, 2: <data>}`, and `clean/current_clean_task/get` and `clean/cur_plan/get` answered
`08 02` (`{1: 2}`) whenever no cleaning job was loaded: when idle, during dock tasks, after a
recall and through a cruise, **and for the first 1 to 5 s after a `clean/start_clean`**, in 19 of
20 starts while field 3 still showed the self test. The first answer that carried the task came 6
to 12 s after the start (20 starts). Of the 247 local polls on 2026-11-17, 223 answered `08 02`; the
24 that carried the task all fell within a cleaning job or in the three seconds after its closing
entry. A client that reads back a second or two after a start should not take `08 02` for a failed
start.

**Over cloud MQTT this unit does broadcast.** A listening client on Narwal's broker, subscribed by topic name, received
`status/robot_base_status` on every change of state and every `status/time_line_status` entry without
sending anything. `status/working_status`, `map/display_map` and `status/download_status`
arrived only while some client was "watching": the app sends `common/active_robot_publish` every
30 s while it is open, and the message carries 60,000 (read as a lifetime in ms; matched by value).
The app's body is `0a0b08d00f10d00f18d00f400010e0d4031800`
(`{1: {1: 2000, 2: 2000, 3: 2000, 8: 0}, 2: 60000, 3: 0}`); the second client of the same
account sends `0a0908d00f10d00f18d00f10e0d403` every 50 s.
On 2026-11-13 these three stopped 60 s after the app's last keep-alive and came back within a
second of its next one (13 stops longer than a minute in the morning recording; no message of
`working_status` or `display_map` came more than 61 s after a keep-alive that day).
`status/point_navi_plan_traj` and the timeline did not depend on it: 2,439 of the 6,695 route
messages of that day, and 33 of its 176 timeline messages, came with no keep-alive in force. For
`working_status` and `display_map` a keep-alive alone was not enough: on
2026-11-17 the app was open and sending it from 14:38 (and the second client since 10:39), and
nothing arrived on `status/working_status` or `map/display_map` until a job started at 15:10:06;
`working_status` then went on through the dock tasks that followed. Whether the local
socket of this robot broadcasts was not tested (the local poller opened one connection
per request and never listened); the project's "Silent on CX7" list (PROTOCOL.md §9) covers it.

**Over the local socket** `status/get_device_base_status`, polled every 5 s through a vacuum-only
job (2026-11-16), answered 31 of 31 times and showed the same field 3 and field 11 changes the cloud
saw, each within seconds; `info/get_clean_time_line` and `clean/current_clean_task/get`, polled
beside it, answered every time as well (53 of 53 requests in all). The "Silent on CX7" list in
PROTOCOL.md §9 is about requests over the local socket and stands; two notes to it:

- `schedule/clean_schedule/get` gave no answer locally on this unit either, and neither did
  `schedule/get` (below).
- `status/working_status`, `map/display_map` and `status/point_navi_plan_traj` are a different
  matter **as broadcasts on the cloud MQTT path**, where the same robot sends all three while a
  client keeps the stream alive (above). `status/point_navi_plan_traj` came about once a second
  whenever the robot drove a planned route: 6,250 messages in a five-hour job on 2026-11-13, and on
  2026-11-17 117 during a two-room job, 25 during a return to the dock, 222 during a cruise and 45
  during a drawn-zone job ([captures §7.2](CAPTURES-CX7-2026-11.md)). No request for it was ever
  seen. So the data exists on the cloud path. Requesting it over port 9002 was not tested; the
  "Silent on CX7" list covers that.

**Topics PROTOCOL.md §11 listed as never probed locally**, on this unit:

- `/config/get` **answers locally**, as PROTOCOL.md §9 already records, and is mapped in
  [SETTINGS.md](SETTINGS.md).
- `/schedule/clean_schedule/get` gave **no answer locally** (2026-11-17 about 16:20, one try;
  `schedule/get` likewise; noted by hand, no raw file was kept), in line with the "Silent on CX7"
  list in PROTOCOL.md §9. The app never sent it either: it keeps schedules on Narwal's server
  ([CLOUD-API.md](CLOUD-API.md)), and saving one put nothing on the cloud MQTT path.
- `/config/volume/set` was **never seen from the app**. The app's volume slider sent
  `config/set` with `{1: n}` (`08 59` = 89, `08 64` = 100; 14 such messages on 2026-11-13 and 2 on
  2026-11-14, mirrored in `config/get` field 2.1). The topic was not sent by us, so whether the
  robot would accept it is still open.

#### Topics seen on the cloud path

Each is a topic the official app or the robot was seen to use, with the direction seen; none is in
the numbered table of PROTOCOL.md §9.

| Topic | Direction | Group |
|---|---|---|
| `/supply/wash_and_dry_mop` | C→R | Dock |
| `/supply/wash_and_dry_mop/response` | R→C | Dock |
| `/supply/dry_station_bag` | C→R | Dock |
| `/supply/dry_station_bag/response` | R→C | Dock |
| `/clean/cur_plan/get` | C→R | Cleaning |
| `/clean/cur_plan/get/response` | R→C | Cleaning |
| `/map/operation` | C→R | Map |
| `/map/operation/response` | R→C | Map |
| `/map/check_map_update_info` | C→R | Map |
| `/map/check_map_update_info/response` | R→C | Map |
| `/map/get_vision_image` | C→R | Map |
| `/map/get_vision_image/response` | R→C | Map |
| `/map/enable_temp_map` | C→R | Map |
| `/map/enable_temp_map/response` | R→C | Map |
| `/task/get_continue_task` | C→R | Task |
| `/task/get_continue_task/response` | R→C | Task |
| `/status/get_device_base_status` | C→R | Status |
| `/status/get_device_base_status/response` | R→C | Status |
| `/status/point_navi_plan_traj` | R→C | Status |
| `/status/streaming_info` | R→C | Status |

Of these, `map/operation` and `status/get_device_base_status` were also exercised over port 9002,
together with three topics of the numbered table (`map/get_editable_map`,
`info/get_clean_time_line` and `clean/current_clean_task/get`). So were `clean/cur_plan/get`
(answered `{1: 2}`, robot idle), `task/get_continue_task` (empty body), `common/get_feature_list`
and `config/get` (read-only probes, 2026-11-17 about 16:20, one try each, noted by hand: no raw
file was kept). The rest were only watched on the cloud path.
`map/get_vision_image` (body `{1: 1, 2: <object number>}`) answered there with the address of an
encrypted picture ([CLOUD-API.md](CLOUD-API.md)); `map/enable_temp_map` and
`task/get_continue_task` are sent by the app by itself and were answered `{1: 2}` and with an empty
body. In the cloud recordings, rows 43 and 44 of the numbered table (`/config/volume/set`), 21
and 22 (`/supply/wash_mop`), 17 and 18 (`/task/cancel`), 29 to 36 and 49 and 50 were subscribed and
never carried a message: the app did not use them. For rows 39 to 42 (`/config/get`,
`/config/set`) see [SETTINGS.md](SETTINGS.md): the app sets the volume with `config/set {1: n}`.

### 2. What the app sends

The commands as the official app sent them on this unit. One row, `supply/dry_dust_bag`, is a
command the app never sent; it is listed because its task shows in the app.

| Topic | On this unit |
|---|---|
| `common/yell` | Robot announces itself ("Robot is here") — used for `locate`. The app's "Locate Robot" sends this with an empty body, one message per press, answered `{1: 1}` (2026-11-17) |
| `common/reboot` | Reboot. The app's "Restart Robot" sends this with an empty body; answered `{1: 1}`. The robot's status stream stopped 5 s later and came back 59 s after that (14:49:39 → 14:50:38); the selected voice pack survived (2026-11-17, seen once) |
| `supply/recall` | Return to dock. The app's "Recall" and the home button of its video view |
| `supply/wash_and_dry_mop` | Wash the mop pads, then dry them. This is what the app's "Wash Mop" ("Wash & Dry Mop" after a job) sends; `supply/wash_mop` was never seen from that app |
| `supply/dry_mop` | Dry mop pads. The app's "Mop drying" (2026-11-17) |
| `supply/dust_gathering` | Empty dust bin into the station. The app's "Dock dust emptying" |
| `supply/dry_station_bag` | Dry and disinfect the dock's dust bag. The app's "Dust bag dry & disinfect" (2026-11-17; also seen once on 2026-11-13, 16:33:50) |
| `supply/dry_dust_bag` | Dry and disinfect the **robot's dust bin**. The app calls the task "Dust cabinet disinfection"; the topic name says "bag", but the dock's bag is `supply/dry_station_bag`. **On this unit the app's Dock panel has no button that starts it**: it starts by itself after a vacuum-only job that ran to its end, and the panel then lists it with a ✕ to end it. Sent by us over port 9002 with an empty body (2026-11-17 20:20:26, and twice more on 2026-11-18): answer `08 01` and a kind-24 entry in field 46 two seconds later each time; the first time the owner saw the Dock panel list "Dust cabinet disinfection" ([captures §13](CAPTURES-CX7-2026-11.md)) |
| `clean/cur_plan/get` | Read back the running plan. The app sends it, empty body, beside `clean/current_clean_task/get` after every start. It answered `{1: 2}` with no job in force, 36 bytes during a two-room job and 736 bytes during a drawn-zone job, the zone's outline included (2026-11-17; [captures §7.1](CAPTURES-CX7-2026-11.md)) |
| `map/get_editable_map` | Editor representation. The app reads it around its edits, with the body `08 01 10 00 18 00` (twice `… 18 01`, of 90 reads); the answer is `{1: 1, 2: <map>, 3: <edit version>, 4: …}`, 12.5 to 14.5 KB, and it answers locally too |
| `map/operation` | Every edit of the app's map editor (rooms, no-go zones, carpets, furniture, layout). Answers with the whole map. Accepted over port 9002 as well (2026-11-16) — see [MAP-FORMAT.md](MAP-FORMAT.md) |
| `map/check_map_update_info` | Sent with an empty body by the app's "Experimental Functions" › "Furniture/Floor Material Updates"; answered `{2: <a map>}` (seen twice: 2026-11-13 16:20:10, 15.7 KB, and 2026-11-17 15:02:15, 15.9 KB; the app action is known for the second only) |

On this unit (2026-11) the app was never seen to send `clean/plan/start`,
`clean/easy_clean/start`, `clean/set_fan_level` or `clean/set_mop_humidity`: every job it started
was a `clean/start_clean`. 

#### Task control and `task/force_end`

Bytes in [captures §2 and §4](CAPTURES-CX7-2026-11.md). The app's messages went over cloud MQTT and
were accepted; the few sent by us over port 9002 are marked.

- `task/pause` (empty body; seen once, 2026-11-13 15:21:23): the robot stops where it is,
  `robot_base_status` 3.2 turns 1 and the
  activity value stays.
- `task/resume` (empty body): "Continue", and also the button "Issue resolved. Continue task." after
  a fault that did not end the job (clean-water tank empty, robot lifted).
- `task/cancel` was never seen from the app.
- Press-and-hold on the pause button sent `task/force_end` alone; no `task/pause` went before it
  (six of seven times; the seventh followed a pause and a resume). To bring the robot home the
  owner then pressed Recall, a separate press that sends `supply/recall`.

`task/force_end` came in five forms:

| Body | App action | Answer | What the robot did |
|---|---|---|---|
| `12 02 01 02` = `{2: [1, 2]}` | "Pause", then press and hold to end, on a running cleaning job (2026-11-13, seven times) | `08 01` | Ended the job and **stayed where it stood** |
| `0a 01 03` = `{1: [3]}` | "End mop drying" in the Dock panel (seen once) | `12 01 01` = `{2: [1]}` | Status `{1: 14, 12: 4}` → `{1: 14, 12: 6}` within 1 s: the mop drying ended, and the dust-bin disinfection that had been running behind it came to the front |
| `0a 02 01 02` = `{1: [1, 2]}` | "End dust bag drying and disinfection" (seen once) | `12 02 01 02` = `{2: [1, 2]}` | Status `{1: 19, 18: 4}` → standby `{1: 1, 3: 1}` within 1 s |
| `0a 01 05` = `{1: [5]}` | The ✕ on "Dust cabinet disinfection" (the app's name for drying and disinfecting the **robot's dust bin**) in the Dock panel (2026-11-17 20:23:40, seen once) | `12 01 01` = `{2: [1]}` | The disinfection ended: its entry left field 46 within 1 s; field 3, showing a mop drying in front, did not change ([captures §13](CAPTURES-CX7-2026-11.md)) |
| empty | Taking over the drive pad in the video view while the robot was returning to the dock (seen once) | `08 01` | The return ended: `{1: 10, 10: 1}` → `{1: 1, 3: 2}` → `{1: 21, 19: 1}` |

Field 1 therefore reads as a list of dock tasks to end: **1 = the dock's dust-bag drying, 3 = mop
drying, 5 = drying and disinfecting the robot's dust bin** (the app's "Dust cabinet disinfection").
This agrees with the integration's `_DOCK_TASK_FORCE_END_PAYLOADS` (`{1: 1}` for the dock bag,
`{1: 5}` for the dust bin, from a Flow 2). The app sends 1 and 2 together for the dust bag. With a
dust-bag drying running the answer was `{2: [1, 2]}` (the one time the app sent it, and both times
we did), that is item 1 ended and item 2 had nothing to end, and
`{1: [1]}` alone, sent by us over port 9002 on 2026-11-18, ended it too. The 2 is most likely the
bag's sterilization: the button ends "dust bag drying and disinfection", and the app's strings
name the two apart (`DUST_GATHERING_STATUS_DRY_STATION_BAG`, `…_STATION_BAG_STERILIZATION`). The unpacked forms the integration sends, `08 01` and `08 05`, were accepted as well
(2026-11-18). The dust-bin
disinfection is not one of the two: it is item 5.

The answer's field 2 reads as one result per listed item, 1 = ended, 2 = nothing to end. On
2026-11-17 at 20:21:13 we sent `{1: [1, 2]}` over port 9002 while a mop drying and the dust-bin
disinfection were running and no dust-bag drying: the answer was `12 02 02 02` = `{2: [2, 2]}` and
nothing stopped. Every answer that carries field 2 fits (nine by 2026-11-18,
[captures §4 and §13](CAPTURES-CX7-2026-11.md)); matched by value. What
the two numbers in field 2 of the 2026-11-13 form stand for is not known.

#### Dock commands

On 2026-11-17 the app sent five of the dock commands (`dry_mop`, `dust_gathering`,
`dry_station_bag` and `wash_and_dry_mop` from its Dock panel, `recall` from the video view), each
with an **empty body** and answered `08 01`. What
`robot_base_status` field 3 did next (bytes in [captures §3 and §4](CAPTURES-CX7-2026-11.md)):

| Command | Field 3 afterwards |
|---|---|
| `supply/dry_mop` | `{1: 14, 12: 4}` after 1 s ("Drying mop"); ended with `task/force_end {1: [3]}` |
| `supply/dust_gathering` | `{1: 19, 18: 1}` for 16 s (emptying), then `{1: 19, 18: 4}` (the dock's dust-bag drying); a timeline entry `{2: 9, 7: 1}` |
| `supply/dry_station_bag` | `{1: 19, 18: 4}` after 1 s (the app: "Drying dock dust bag", about 5 hours) |
| `supply/wash_and_dry_mop` | `{1: 14}` for 1 s, `{1: 14, 12: 3}` for 2 min 23 s ("Mop washing with hot water"), then `{1: 14, 12: 4}`; a timeline entry `{2: 4, 3: {1: 6}}`. With the robot off the dock (2026-11-13) it first drove home |
| `supply/recall` | `{1: 10, 10: 2}` after 1 s; field 11 read 2 (docked) 12 s later, the robot having been driven close to the dock by hand |
| `supply/dry_dust_bag` (sent by us over port 9002, not by the app) | No change while a mop drying was in front (`{1: 14, 12: 4}`); field 32 gained `{1: 14, 12: 6}` and field 46 a kind-24 entry. After a vacuum-only job the same task shows in field 3 as `{1: 14, 12: 6}` |

The app lets the user start a job while the dock is drying. A start ended a running mop drying
(four times) and a running dust-bin disinfection (three times). The dock's dust-bag drying was not
ended by it: it stayed listed in fields 32 and 46 under the same task number through 14 starts and
was the state in field 3 again after each job that did not end in a fault (2026-11-13; after the
two that did, the list was empty). A start during a mop wash was not
seen.

The app's words for the robot's dust bin and the dock's dust bag (its "dust cabinet" is the robot's
bin, not a part of the dock), with the string keys behind them, are set out in
[PROTOCOL.md §5](PROTOCOL.md#the-robots-dust-bin-and-the-docks-dust-bag-the-apps-words).

#### Not found: what starts a cruise, and what carries manual driving

(2026-11-17.) Two things the app does left no
command on any of the 216 topic names the cloud listener was subscribed to:

- **A cruise** ("Cruise": the robot drives to chosen points and takes pictures). The one cruise
  seen was started by a schedule, and no start message appeared at its start time ([below](#cruise-is-a-job-of-its-own)).
- **Driving by hand** from the app's video view. The robot was driven in two stretches, about a
  minute from 15:39:14 and half a minute from 15:41:46. The cloud listener was not connected from
  15:39:35 to 15:41:23, which covers most of the first stretch; in the roughly 50 s of driving it
  did hear there was no drive command on a subscribed topic. The phone's web traffic does name
  one: the app's own request log, posted to its telemetry host, records
  `telecontrol/set_manual_control_mode` = `MANUAL_CONTROL_MODE_JOYSTICK`, an MQTT request on a
  topic the listener did not subscribe to, at the start of each stretch (15:39:12, 15:39:14 three
  times, 15:41:46), each answered by the robot. How the stick movements themselves travel was
  not seen: that log holds no further `telecontrol/…` request ([Part 2](#part-2-open-questions)).
  The video itself is set up by web calls ([CLOUD-API.md](CLOUD-API.md)).

A topic name outside the listener's list would also explain both. What the robot's status showed during each is in [section 3](#robot_base_status-on-one-cx7).

#### Narwal's own names for the clean command's fields

(2026-11-17.) Two of the app's web calls
carry the clean command's task as JSON ([CLOUD-API.md](CLOUD-API.md)): the **task record** the app lists
under "Task record" (snake_case names, plain numbers) and the **schedule call** (camelCase names,
enum values by name). Set against the protobuf of the starts they record (the two-room start of
2026-11-17 15:10:05 and the zone start of 16:09:57; bytes in [captures §1](CAPTURES-CX7-2026-11.md)):

| Protobuf | Narwal's name | Values seen | How sure |
|---|---|---|---|
| `CleanTask` 1 | `map_id` | 1 | Matched by value; the robot has one map |
| `CleanTask` 2 | `items` | one per room or zone | Confirmed: two rooms, two items |
| `CleanTask` 3 | `option` | `{1: 0, 5: 0}`, `{1: 1, 5: 0}` | |
| `CleanTask` 3.1 | `enable_smart_mode` | 0 "Custom", 1 "Freo Mind" | Confirmed by an app action (2026-11-13) |
| `CleanTask` 5 | `task_type` | 1 to 4, moving with the mode (below) | Matched by value |
| `CleanItem` 1 | `zone` | | Confirmed |
| `ZoneOption` 1 | `zone_type` | 1 room, 2 drawn zone, 3 whole house | Confirmed |
| `ZoneOption` 2 | `zone_id` | room id; 1 for a drawn zone | Confirmed |
| `ZoneOption` 3 | `selection_bounds` | the four corners of a drawn zone | Confirmed: same numbers on both sides |
| `ZoneOption` 4 | `cleaning_bounds` | the outline of a drawn zone, cell by cell | Confirmed: same numbers on both sides |
| `CleanItem` 2 | `param` | | Confirmed |
| `CleanItem` 3 | `order` | 1, 2, …; 0 for whole house | Confirmed by an app action |
| `CleanParam` 1 | `mode` | 2 vacuum, 3 mop, 4 vacuum and mop, 5 vacuum then mop | Confirmed |
| `CleanParam` 2 | `fan_level` | 1 to 4; the cleaning sheet calls them "Noise Reduction", "Standard", "Turbo", "Max" | 1 to 3 confirmed; 4 seen only as a Freo Mind default |
| `CleanParam` 4 | `mop_humidity` | 1 "Slightly dry", 2 "Standard", 3 "High" | Confirmed |
| `CleanParam` 5 | `sweep_time` | vacuum passes, 1 or 2 | Confirmed |
| `CleanParam` 6 | `mop_time` | mop passes, 1 or 2 (3 by position, not sent) | Confirmed |
| `CleanParam` 8 | `overlap_level` | 1 "Standard", 2 "Intensive" (coverage precision) | Confirmed |
| `CleanParam` 9 | `enable_smart_mode` | 0 or 1, in step with `option` 3.1 in the app's starts | Confirmed |
| `CleanParam` 3, 7, 10 | `mop_strength_level`, `sweep_mop_sync_time`, `enable_heavy_dirty_clean` | 3 = 1, 7 = 1, 10 = 0 in every start seen | Matched by order: the task record's detail view lists ten `param` names, and the seven placed above sit at positions 1, 2, 4, 5, 6, 8 and 9 of that list, which leaves these three for 3, 7 and 10 |

Things to know about these names:

- The record lists more `option` names that have no tag yet: `enable_smart_deep_clean`,
  `enable_massive_dirty_clean`, `enable_maintain_after_clean`, `is_need_rebuild_map`,
  `build_new_map_before_clean`, `is_calibration` (all false in the record read). `option` tag 5 is
  unnamed. The record also has `excluded_room_ids`, `maintain_floor_items` and `debug_option`,
  with no protobuf counterpart seen.
- The record is not a copy of what was sent: for a vacuum-only job it had `mop_humidity: 0` and
  `mop_time: 0` where the app had sent 2 and 1. The robot's own read-back drops the same fields
  (below), so the tidying may be the robot's rather than the server's.
- The schedule call gives enum value names: `ZONE_TYPE_ROOM`, `CLEAN_MODE_SWEEP_MOP_SYNC` (the
  app's "Vacuum and mop"), `FAN_LEVEL_NORMAL`, `MOP_STRENGTH_LEVEL_NORMAL`, `MOP_HUMIDITY_NORMAL`,
  `OVERLAP_LEVEL_NORMAL`, `TASK_TYPE_SCHEDULED`, `SCHEDULE_TRIGGER_TYPE_CRON`. Going by the
  prefixes the enum types are `ZoneType`, `CleanMode`, `FanLevel`, `MopStrengthLevel`,
  `MopHumidity`, `OverlapLevel`, `TaskType`. Only these eight value names were seen. The number
  behind each name was not seen side by side; `CLEAN_MODE_SWEEP_MOP_SYNC` = 4, and
  `FAN_LEVEL_NORMAL` and `MOP_HUMIDITY_NORMAL` = 2, are matched by the app's labels only; no number
  is offered for the other two `…_NORMAL` names.
- **The mode travels twice.** `CleanParam` 1 and `CleanTask` 5 moved together in every start
  (2026-11-13): vacuum 2 and 1, mop 3 and 2, vacuum and mop 4 and 4, vacuum then mop 5 and 3.
- **The readback drops what the mode does not use.** `clean/current_clean_task/get` with "Custom"
  repeated the start minus some `CleanParam` tags: vacuum only kept 1, 2, 5, 8; mop only 1, 3, 4, 6,
  8; vacuum and mop 1 to 8; vacuum then mop 1 to 6 and 8. Tag 3 is therefore kept wherever the job
  mops and tag 7 only for vacuum and mop.

#### Room order

(2026-11-17.) **The order travels in the start message
and nowhere else.** Choosing and dragging rooms on the app's "Adjust cleaning sequence" screen sent
nothing to the robot and made no call to an app service (the saved order was only reported to
Narwal's telemetry host). The start then lists the rooms in the chosen
order and numbers them in `CleanItem` 3. Hallway (room 4) first, Toilet (room 5) second:

```
0a4a0801121e0a0408011004121408021002180120022801300138014001480050001801121e0a04080110051214080210021801200228013001380140014800500018021a04080028002801
                ^^^^^^^^ room 4                                     ^^^^ order 1^^^^^^^^ room 5                                     ^^^^ order 2
```

The robot went to the Hallway first (timeline, [captures §2.3](CAPTURES-CX7-2026-11.md)). At that
moment its configuration held a different order: `config/get` field 2.18 was
`{1: 1, 2: 3, 4: {3: 05 04 06 07 01 02 03, 4: 1}}`, Toilet before Hallway. That list is 18.4.3,
the robot's own; no "House Cleaning Order" was set in the app at the time (see
[SETTINGS.md](SETTINGS.md)). It did not override the order in the start. Seen once, with list order and `order` values in agreement; which of the two decides
was not tested. Room ids are per map and change when rooms are merged
([MAP-FORMAT.md](MAP-FORMAT.md)); read them from the map before each start.

#### A drawn zone

(2026-11-13 and 2026-11-17.) A zone drawn on the app's
map is one `CleanItem` whose zone is

```
ZoneOption { 1: 2                       // zone_type: drawn zone
             2: 1                       // zone_id; the app shows "Area1"
             3: [ {1: x, 2: y} ×4 ]     // selection_bounds: the rectangle as drawn
             4: [ {1: x, 2: y} ×n ] }   // cleaning_bounds: its outline, one map cell at a time
```

Coordinates are whole map cells (60 mm, see [MAP-FORMAT.md](MAP-FORMAT.md)), sent as
varints: a negative value is 64-bit two's complement. The app writes a zero out (`10 00`); the
robot's read-back of the task leaves it out. The start of
2026-11-17 16:09:57 was 758 bytes: corners (7, 3) (19, 3) (19, −13) (7, −13) and 56 outline points
for a rectangle of about 0.7 × 1 m. It begins

```
0af305080112e6050acb05 0802 1001 1a0408071003 1a0408131003 1a0d081310f3ffffffffffffffff01 1a0d080710f3ffffffffffffffff01 2204080710032204080810…
```

and is whole in [captures §8](CAPTURES-CX7-2026-11.md). **That job ran to a normal end** (timeline
`1.5 = 1`; 101 s from the start command to the closing entry, 61 s of them in the zone), the first
zone job seen to do so. The three zone starts of 2026-11-13 ended with fault 0x02310001 42 s after
the robot began the zone, and so did the one room job started after them (16:28). A zone of
1.4 × 3 m carried 180 outline points.

This is where `ZoneOption` field 4 has a use. The "field 4 was never required" correction in PROTOCOL.md §10
is about room cleans, and the app's room starts agree with it: they carry neither
field 3 nor field 4. For a drawn zone the app sends both. **Whether the robot needs field 4 for a
zone, or the four corners are enough, was not tested**: the app's zone starts, and the one zone
start sent by us over port 9002 (2026-11-25, accepted and run), all carried both.

While a zone job runs, `robot_base_status` 3.4 reads 4, `working_status` field 6 carries the zone's
id, and the timeline marks the zone as it marks a room ([timeline](#statustime_line_status-on-one-cx7)).

#### Cruise is a job of its own

(One cruise, 2026-11-17 15:59.) The app's "Cruise" sends
the robot to chosen points to take pictures. The one seen was started by a schedule set one minute
ahead; a cruise schedule is a map id and a list of points in map cell coordinates, with no cleaning
parameters at all ([CLOUD-API.md](CLOUD-API.md)). On the robot's side:

- No `clean/start_clean` and no other command appeared on a subscribed topic at the start time.
  How the schedule reaches the robot was not seen.
- `robot_base_status` 3.1 = **24** with the stage in 3.22 ([section 3](#robot_base_status-on-one-cx7)).
- `clean/current_clean_task/get` and `clean/cur_plan/get` answered `{1: 2}` at the start.
- `status/working_status` carried the cruise points as text in field 7 and a progress block in
  field 20 ([`working_status`](#statusworking_status)).
- `status/point_navi_plan_traj` carried the planned route about once a second.
- `status/video_cruise_task_status`, a topic name from the app's strings, was subscribed and
  stayed silent.

### 3. `status/robot_base_status`

PROTOCOL.md §7 describes a CX7, another owner's, on which this message was "close to useless as a
state signal": field 3 read `{1: 19, 18: 1}` and did not change across 40 s of polling while the
robot drove back to its dock. **On this unit the message was a usable state signal.**
`status/get_device_base_status` polled every 5 s over port 9002
followed three cleaning jobs, a cruise, a manual drive and the dock's chores, showing every state
that lasted longer than the 5 s between polls, each within one poll of the cloud's `status/robot_base_status`. `{1: 19, 18: 1}`, the value the first
robot sat on, appeared here only for the 16 s in which the dock emptied the dust bin after
`supply/dust_gathering` (seen twice). State 19 did stand in field 3 while this robot was off the
dock, as `{1: 19, 18: 4}` with field 11 = 1, in six stretches on 2026-11-13. Whether the two robots
differ, or the first was watched for too short a time to tell, is not known.

Fields of the message, as this unit used them (the others are in PROTOCOL.md §7):

| Field | On this unit |
|---|---|
| 1 | Empty when healthy. A fault fills it with a message `{1: code, 2: 2, 3: text}` for some seconds; see [Faults](#faults-on-one-cx7) |
| 3 | The state in front: `3.1` the kind of state, with the activity in a sub-field of its own per kind ([below](#robot_base_status-on-one-cx7)) |
| 3.2 | `1` = held up: paused by the user, held by a fault, or a dock chore waiting behind another |
| 11 | Dock flag: 1 off the dock, 2 on the dock, 3 on the dock and charging (the 3 tested against the app; see [Field 11](#field-11-on-one-cx7)) |
| 32 | Repeated; each entry has the form of field 3. Reads as every state that is active or paused at once ([Field 32](#field-32-on-one-cx7)) |
| 46 | The tasks that are running: number, kind, stage, paused ([Field 46](#field-46-on-one-cx7)). Other models use field 48 for a task list (PROTOCOL.md §7); this unit sent none |

#### `robot_base_status` on one CX7

Recorded 2026-11-13 to 2026-11-17 from the cloud's `status/robot_base_status` and, for the jobs of
2026-11-16 and 2026-11-17, from `status/get_device_base_status` over port 9002 as well; the two
carry the same message and agreed wherever both were recorded. Not seen with the local poll
running: any mopping job (3.5, 3.6, 3.7), a pause from the app, a job ended from the app, a
recharge. Those rest on the cloud recording of 2026-11-13 alone. Bytes: [captures §2 to §5, §8, §9, §12](CAPTURES-CX7-2026-11.md).
This is what one robot showed. It differs from PROTOCOL.md §7 in these places; that document's
readings stand for the models they were measured on.

| | PROTOCOL.md §7 | This unit |
|---|---|---|
| 3.1 = 2 | `DOCKED_V2`, on the dock; on two Flow 2 robots also while cleaning off the dock | A vacuum-only job is running |
| 3.1 = 4 | `CLEANING` | A vacuum-then-mop job is running |
| 3.1 = 5 | `CLEANING_ALT`, observed while the robot was stuck | A vacuum-and-mop job is running |
| 3.1 = 10 | `DOCKED` | Returning to the dock after `supply/recall` |
| 3.1 = 14 | `CHARGED` | Docked, with a dock chore |
| 3.1 = 19 | `TASK_COMPLETED`, transitional, returning to base | The dock's dust path, straight after a job, on or off the dock; it stood for hours on the dock |
| 3.7 | `1` = returning to dock | The activity of a vacuum-then-mop job |
| 3.10 | Dock sub-state (1 = docked, 2 = docking) | During a return: 1 while driving home, 2 for the approach, as in #142 |
| 3.18 | `4` = dust-bag drying on a Flow 2; `1` on a CX7 | 4 = the dock's dust-bag drying; 1 only for the seconds of a dust emptying |

**3.1 followed the kind of job, not the activity:**

| 3.1 | Seen while | Activity in | How sure |
|---|---|---|---|
| 1 | Standby, on or off the dock; also where the robot stands after a fault that ended a job | 3.3 (1, 2, 4, 6: below) | Matched by timing |
| 2 | A vacuum-only job is running | 3.4 | Confirmed by app actions |
| 3 | A mop-only job is running | 3.5 | Confirmed |
| 4 | A vacuum-then-mop job is running | 3.7 | Confirmed |
| 5 | A vacuum-and-mop job is running | 3.6 | Confirmed |
| 10 | Returning to the dock after `supply/recall` | 3.10 | Confirmed |
| 14 | Docked, with a dock chore | 3.12 | Matched by timing |
| 19 | Straight after a job, on or off the dock; the dock's dust path | 3.18 | Matched by timing |
| 21 | Driven by hand from the app's video view | 3.19 = 1 | Matched by timing; one session |
| 24 | A cruise is running | 3.22 | One cruise |

The job value stayed through mop washes, a mid-job recharge, a pause and a fault that could be
resumed. In the one recharge seen the robot went home at 10 % battery and resumed at 80 %. A client
that reads only 3.1 sees "cleaning" for the whole of a five-hour job.

**Activity within a job, one sub-field per mode, each with its own numbering:**

| Activity | Vacuum only 3.4 | Mop only 3.5 | Vacuum and mop 3.6 | Vacuum then mop 3.7 |
|---|---|---|---|---|
| Self test | 8 | 12 | 12 | 14 |
| Auto-empty at the start (16 s; not at every start) | 12 | | | 18 |
| Leaving the dock | 7 | 11 | 11 | 13 |
| Vacuuming | 3 | | | 7 |
| Mopping | | 7 | | 9 |
| Vacuuming and mopping together | | | 7 | |
| Working a drawn zone | 4 | | | |
| Acquiring its position | 5 | | | |
| Returning to wash the mop | | | 2 | 2 |
| Washing the mop | | 4 | 4 | 4 |
| Returning to charge, and charging (the value stayed through the whole recharge) | | | | 6 |
| Driving home when done | 6 | | | |

The 3.7 column is matched to app screenshots. In 3.4, values 8, 12, 7 and 3 were read off the app
in that order while they ran (2026-11-16), and 4 came with the app's text "Area cleaning in
progress" (2026-11-17); 5 and 6 are from the order of events. Not in the table: 3.7 = 8 (349
messages, 2026-11-13 09:33 to 09:42, with 3.14 = 6 beside it in the 342 up to 09:38:51, while the
robot treated a detected spill; the app's status line read "Mopping in progress" at 09:34) and
3.7 = 11 (one message).

**On the dock:**

| Field 3 | The app showed | How sure |
|---|---|---|
| `{1: 14, 12: 1}`, `{1: 14, 12: 2}` | A wash-and-dry request accepted; driving home for it | Matched by timing (2026-11-13) |
| `{1: 14, 12: 3}` | "Mop washing with hot water" | Confirmed by an app action |
| `{1: 14, 12: 4}` | "Drying mop" (planned 5 h) | Confirmed: switched on and off from the app |
| `{1: 14, 12: 6}` | "Dust cabinet disinfection": the robot's own dust bin being dried and disinfected (planned 45 min). It followed each of the six vacuum-only jobs that ran to their end; it was not seen after jobs that mopped, nor after jobs ended by a fault or by `task/force_end` | Confirmed |
| `{1: 19, 18: 1}` | Dust emptying, 16 s | Confirmed |
| `{1: 19, 18: 4}` | "Drying dock dust bag": the bag in the dock (about 5 h) | Confirmed |

**Return, manual drive and cruise:**

| Field 3 | Seen while | How sure |
|---|---|---|
| `{1: 10, 10: 2}` | The first value in all seven returns recorded, and the only one in two short ones (31 s and 12 s to the dock); in four it came back for the approach to the dock | This is the 3.10 of [#142](https://github.com/sjmotew/NarwalIntegration/issues/142) |
| `{1: 10, 10: 1}` | In between, while the robot drove home: 5 to 8 s in four returns of 2026-11-13; not at all in the fifth, nor in the second return of 2026-11-17; for over a minute in the first return of 2026-11-17, in which the robot failed to find its way home (the owner watched) and which `task/force_end` ended | [#142](https://github.com/sjmotew/NarwalIntegration/issues/142) reads them as 1 travelling, 2 docking, which fits here. 3.13 runs the same way on a return to wash the mop (1 driving back, 2 docking; matched by timing) |
| `{1: 21, 19: 1}` | The robot is driven from the app's video view. In field 3 once, for 31 s, when nothing else was running (a return had just been ended with `task/force_end`). In an earlier drive that began on the dock during a mop drying, field 3 stayed `{1: 14, 2: 1, 12: 4}` and `{1: 21, 19: 1}` showed only as the last entry of field 32 | Matched by timing; one session |
| `{1: 24, 22: 1}` | Cruise, first 5 s on the dock; again for 8 s after leaving it | One cruise; names from the order of events |
| `{1: 24, 22: 4}` | Cruise, leaving the dock | |
| `{1: 24, 22: 3}` | Cruise, driving the points (3 min 12 s) | |
| `{1: 24, 10: n, 22: 6}` | Cruise, points done, going home; 3.10 ran 1, 3, 1, 2 beside it | |

**Standby** is `{1: 1, 3: n}`. 3.3 = 1 was seen only on the dock: after a task ended there, after a
restart, and when the robot was set back on the dock after standing off it with 2. It turned
6 after about 15 minutes of standing idle (seen twice, 2026-11-17), and 6 is what a long-idle robot
showed. 2 was seen only off the dock (after a fault that ended a job, and after `task/force_end` on
a return). 4 was seen once, for 45 s off the dock on 2026-11-13; field 20 read 2 through the first 15 s
of them.

**3.2 = 1 reads as "held up", not only "paused by the user".** It was seen after `task/pause`; from
one or two seconds after a fault block appeared (robot lifted, clean-water tank empty) until the
job went on, with the activity value unchanged beside it: in three of the four cases that was one
to three seconds after `task/resume`, in the fourth (2026-11-13 14:31) the flag was gone four
seconds before the app's `task/resume` was recorded; and on dock chores that wait for another
one: `{1: 19, 2: 1, 18: 4}` (the dock's dust-bag drying paused) and `{1: 14, 2: 1, 12: 4}` (mop drying
interrupted when the robot was driven off the dock).

#### Field 11 on one CX7

**1 = off the dock, 2 = on the dock, 3 = on the dock and charging.**

- **1 and 2** mark off the dock and on it, in every job recorded.
- **3 is charging, by the official app's own reading of the field.** This was tested, not
  inferred: with the robot standing full on its dock, the status message was altered on its way to
  the app, and the app showed its charging sign with field 11 = 3 and the battery below 100, and
  not with 2 or at 100 (iOS app 2.11.90, 2026-12-07):

  | The app was sent | The app showed |
  |---|---|
  | 100 %, field 11 = 2 (unaltered) | 100 %, not charging |
  | 60 %, field 11 = 2 | 60 %, not charging |
  | 60 %, field 11 = 3 | 60 %, charging |
  | 100 %, field 11 = 3 | 100 %, not charging |
  | 99 %, field 11 = 3 | 99 %, charging |

- **The battery figure agrees**, and it is what ties the reading to the charger. In the recordings
  it rose 121 times: 120 times in a message with field 11 = 3, once in the first message with 1 as
  the robot left the dock, and never in a message with 2. Docked below 100 % with field 11 = 2 for
  about an hour in all, it never rose.

For a client:

- **Charging is `field 11 == 3`.** To match the app, show it only while the battery is below 100.
- **Docked is not the same as charging.** Below 100 % the robot read 2, and the battery did not
  rise, while the dock was busy with something else (washing or drying the mops, collecting dust,
  disinfecting the robot's dust bin), for the first seconds after a docking, and in standby at
  98 %, too little below full for a charge to start.
- **At 100 % it still reads 3 at times** (six stretches of 7 s to 16 minutes on one afternoon, four
  of them right after a docking). That fits charging too: 100 is the gauge's estimate, and the
  charger goes on topping the pack off after the figure has reached it. The app shows no sign then.

The data, and how the test was done, are in [captures §3.6](CAPTURES-CX7-2026-11.md). This replaces
two earlier readings by the same contributor ("on the dock while a job is in progress", then "it
follows the mop drying"); how they came about is in PROTOCOL.md §10.
[#142](https://github.com/sjmotew/NarwalIntegration/issues/142) lists 3 on another CX7 as "paused,
after a task ends, and just before a clean starts". Those can all be moments on the dock, where
this reading puts charging; it was not checked against that unit's data.

#### Field 32 on one CX7

Field 32 is repeated and each entry has the form of field 3. In every message recorded its first
entry equalled field 3; at times it holds more. It reads as the list of everything that is
running or waiting, where field 3 shows only the one in front
([captures §5.2](CAPTURES-CX7-2026-11.md)):

```
field 3 = {1: 14, 12: 4}     field 32 = {1: 14, 12: 4}  {1: 14, 12: 6}  {1: 19, 2: 1, 18: 4}
                             mop drying, dust-bin disinfection, dock dust-bag drying (paused)
field 3 = {1: 2, 4: 3}       field 32 = {1: 2, 4: 3}  {1: 19, 18: 4}
                             vacuuming; the dock's dust-bag drying goes on meanwhile
field 3 = {1: 14, 2: 1, 12: 4}   field 32 = {1: 14, 2: 1, 12: 4}  {1: 19, 2: 1, 18: 4}  {1: 21, 19: 1}
                             driven by hand; mop drying and dust-bag drying held up
```
When the first sample was taken the app's Dock panel listed "Drying mop", "Dust cabinet
disinfection…" and "Dust bag drying paused", in that order (screenshot of 15:23:32). This reading
was made from the recordings afterwards; no test was built around it.

#### Field 46 on one CX7

**Field 46 reads as the list of tasks running, each with a number, a kind and a stage.** This is
our reading of the recordings of 2026-11-13 to 2026-11-17 and of a test on the evening of
2026-11-17 in which `supply/dry_dust_bag` and `supply/dry_station_bag` were sent over port 9002 and
stopped with `task/force_end`, the app open beside them; the kinds for mop care and dust emptying
come from commands the app sent ([captures §13](CAPTURES-CX7-2026-11.md)).
A second CX7 on the same firmware shows the same field in issue #171. Idle is `{1: {2: {1: 1}}}`.
Each entry of `46.1`:

| Path | Reads as | How sure |
|---|---|---|
| `46.1[].1` | A counter, not a task code: a running number that rose with every new task (by 3 to 6 per dock task, once by 9 after a wash-and-dry that began off the dock; more across a job). It starts over: it was absent (a 0, which protobuf leaves out) on the first job recorded on 2026-11-13, on the first task after the restart of 2026-11-17 and after three of the four faults that ended a job on 2026-11-13, with low numbers following; after the fourth, the next tasks carried 22 and then 2. A number can stand again after such a new start: 7, the number of the morning's dock-bag drying on 2026-11-13, stood on a dock-bag drying again after the faults of the afternoon, and the recordings cannot tell whether that was a new task or the old entry come back. The dock-bag drying carried 7, 3, 2, 23, 8, 40, 45, 144 and 149; `supply/dry_station_bag` sent twice with a stop between gave 144, then 149 | A new number for the same command: confirmed by commands sent. That it starts over: seen after one restart and after faults, not tested |
| `46.1[].2` | The kind of task, then its stages. Either `{1: kind}` alone, or a list whose first element holds the kind and whose later elements hold stages; more than one stage can be listed (a job heading home for a mop wash showed 20 and 4 together). In a vacuum-then-mop job, once it is past the self test and the auto-empty, the second element is another `{1: 3, 2: {…}}` and the stages come after it. The kind and stage elements can carry further sub-fields beside 1. An entry may lack field 2 altogether: for 16 s on 2026-11-17 the task that a dust emptying had just displaced was listed with its number only. A parser should take the kind from the first element and accept an entry without one | Kinds matched to commands sent and to app actions |
| `46.1[].3` | `1` = paused: in every recorded status message an entry carried it exactly when field 32 held a paused state (`2: 1`), such as `{1: 19, 2: 1, 18: 4}` while the app read "Dust bag drying paused" | Matched by value |

| Kind | Task (the app's name) | Started by | `task/force_end` item |
|---|---|---|---|
| 1 | Idle | | |
| 3 | A cleaning job. Stages: 18 starting, 12 auto-empty, 5 leaving the dock, none while cleaning, 4 heading home, 20 washing the mop, 17 returning to charge and charging; 8 in nine messages, eight of them while field 3.4 read 5 (acquiring its position) | A job start | |
| 4 | Returning to the dock | `supply/recall` (six of the seven seen; the seventh began while the listener was not connected) | |
| 9 | Mop care ("Drying mop"). Stages: 18, 20 washing, 21 drying; a drying alone shows 21 throughout | `supply/dry_mop`, `supply/wash_and_dry_mop` | 3 |
| 12 | Dust emptying, about 16 s; kind 25 follows by itself | `supply/dust_gathering` | |
| 13 | Seen in two stretches only, the two in which the robot was driven by hand from the video view (2026-11-17; matched by timing) | | |
| 24 | Drying and disinfection of the robot's dust bin (the app: "Dust cabinet disinfection"); followed each vacuum-only job that ran to its end, by itself; the app has no button that starts it | `supply/dry_dust_bag` (sent by us; the app never sent it) | 5 |
| 25 | Dock dust-bag drying and disinfection ("Drying dock dust bag", about 5 hours) | `supply/dry_station_bag`; follows every emptying by itself | 1 (the app sends 1 and 2 together; 1 alone ended it when we sent it, 2026-11-18) |
| 28 | A cruise. Stages seen: 18, 5, 29 (driving the points), 4, 8 | A schedule | |

So field 3 shows the task in front, field 32 the states of all of them (but for the 16 s above, the
two lists had the same number of entries in every message), and field 46 adds kind,
stage and a number. When the disinfection of the robot's dust bin started beside a running mop drying
(2026-11-17 20:20:28), field 3 did not change, field 32 gained `{1: 14, 12: 6}` and field 46 a
kind-24 entry. Starting the dock-bag drying ended a running mop drying (20:24:10, seen once); a wash
and dry started during a dock-bag drying, and both stayed listed, the dock-bag drying paused behind
it (15:29). For telling the dock's tasks apart on
this unit, the kind in field 46 was enough, the two drying tasks included.

### 4. Other broadcasts

#### `status/working_status`

Whether this robot answers or broadcasts `status/working_status` locally was not tested; the
project's "Silent on CX7" list (PROTOCOL.md §9) covers it. The cloud path delivered it twice a second,
with the counters moving once a second, while a client kept the stream alive and a job or a dock
chore was running; a keep-alive alone did not bring it ([section 1](#1-reading-and-listening)).
What the fields held ([captures §3.2, §9, §10](CAPTURES-CX7-2026-11.md)):

| Field | Seen | How sure |
|---|---|---|
| 1 | Progress in **percent** (`50.0`, `100.0`), not 0..1. It counts the mop washes too: a single combined pass stood at 58 % when the robot went home to wash | Matched to app screenshots (2026-11-13) |
| 2 | Cleaned area, m² | Matched to app screenshots |
| 3 | Cleaning time, seconds. The app shows whole minutes, rounded down | Matched to app screenshots |
| 4 | Absent from every message recorded | |
| 5 | Repeated, one entry per room of the job: `{1: room id, 2: vacuum rounds done, 3: mop rounds done, 4: combined rounds done}` | 5.2 and 5.3 confirmed against the app; 5.4 and 5.1 matched by value |
| 6 | The room being cleaned; in a drawn-zone job the zone's id | Confirmed for rooms |
| 7 | During a cruise: text, `{"task":"[x: …\ny: …\n, x: …]"}`, the cruise points in map cells | One cruise |
| 8, 9 | Mop drying: seconds so far, and 18000 (the app's "about 5 hours"). Field 8 appeared 3 s after `supply/dry_mop` and with the drying state after a wash, counted by one a second, stood still from the moment the drying was paused by a manual drive (17 s before the robot left the dock), and went when the drying was ended | Matched by timing |
| 10, 11 | Disinfection of the robot's dust bin (the app's "Dust cabinet disinfection"): seconds so far, and 2700 (45 min). Field 10 began within two seconds of field 3 turning `{1: 14, 12: 6}` (six onsets) and counted on through a mop drying that ran in front of it | Matched by timing |
| 12, 13 | The drying of the dock's dust bag: seconds so far, and 18000 (5 h; PROTOCOL.md §7 has 13 as `totalDryStationBagTime`). Field 12 began at 1 two to three seconds after each `supply/dry_station_bag` the app sent and counted by one a second | Matched by timing |
| 15 | 600 in every message | |
| 19 | `{1: 1}` while the dust-bin disinfection runs, that is while field 32 holds a `{1: 14, 12: 6}` entry, also when another task is the one in field 3; empty otherwise | Matched by value (2026-11-17) |
| 20 | During a cruise: `{1: start time (ns), 2: seconds running, 3: points set, 4: points done}`. 20.2 stood still while the robot was held up by a fault; 20.4 went 1, 2, 3 as the app showed "Cruise point completed n/3" | Matched by value; one cruise |

#### `map/display_map`

On the cloud path (the local socket was not tested for it; see "Silent on CX7" in PROTOCOL.md §9)
the positions in 1.1 are **map grid cells of 60
mm**, not decimetres: 12,282 positions of one
job, drawn 1:1 on the map's grid, lie on the floor and trace the furniture. The message arrived
twice a second. Its field 7 does not match the table in PROTOCOL.md §7 either. In every one of the 19,356
messages recorded, 7.1 and 7.2 held two running numbers (7.2 is always 7.1 + 6; they step by one
and start low again with a new job), not a width and a height; 7.3 held a zlib blob that unpacks
to between 0 and 5.6 KB and never to 7.1 × 7.2 bytes; and 7.7 held a second zlib blob. Beside them
came, at times, detected objects (7.5, 7.6) and treated spills (7.8, 7.9). That table stands
for the models it was measured on. Details are in [MAP-FORMAT.md](MAP-FORMAT.md).

#### Smaller ones

| Topic | On this unit |
|---|---|
| `status/point_navi_plan_traj` | The route the robot plans to drive next: `{1: [{1: x, 2: y}, …]}`, float32, map cells. On this unit **broadcast on the cloud path** about once a second whenever the robot drove a planned route (cleaning jobs, a return to the dock, a cruise); see [section 1](#1-reading-and-listening) |
| `status/streaming_info` | Cloud path: about once a second while the app's live video is open, `{1: counter, 3: 1, 6: n, 7: n}`, with 4 in most messages and 5 in a few (31 of the 423, in four runs of 4, 9, 9 and 9 messages, held 1 and 7 only); it stops when the viewer leaves (2026-11-17). The video itself does not travel on these topics ([CLOUD-API.md](CLOUD-API.md)) |

On this unit (2026-11) `status/download_status` arrived on the cloud path as `08 02`
(`{1: 2}`) about four times in five seconds whenever a client's keep-alive was in force, idle or
working, and stopped 60 s after the last keep-alive, like `working_status`. During four voice-pack
downloads it carried more, for 12 to 20 s each:
`{1: 2, 2: percent, 3: 1 while loading and 2 when done, 5: language code, 6: pack id}`, for example
`08 02 10 24 18 01 2a 02 65 6e 32 08 43 58 58 5f 30 30 30 31` (36 %, "en", `CXX_0001`). The first
message of a download had field 3 alone, and the percentage appeared a few seconds in.

#### `status/time_line_status` on one CX7

The robot pushes the rows and status lines of the app's timeline
as entries of field 1: usually one entry per message, at times two or three (field 1 is repeated;
6 of the 208 messages recorded). On the cloud path it came whenever a job, a dust emptying, a mop
wash or a cruise produced an entry (three of the seven recordings; the other four held none of
these), in every mode, and it needs no keep-alive: 33 messages arrived more than a minute after
the last one. Locally, `info/get_clean_time_line` returns the same
entries as a list in field 2.1, with the same time stamps ([below](#the-timeline-over-the-local-socket)). Read from two full days of jobs with the app beside them; bytes in
[captures §2.3, §8, §9](CAPTURES-CX7-2026-11.md).

Everything sits inside field 1:

| Field | Meaning | How sure |
|---|---|---|
| 1.1 | Time stamp, nanoseconds since the epoch | Matched by value |
| 1.2 | Phase: 1 start and dock work, 4 cleaning, 5 fault, 6 job ended, 9 emptying the dust bin | Confirmed against the app |
| 1.3 | With phase 4: `{1: status, 2: work block, 5: strategy card}`. In a job's first entry (phase 1): `{6: flags}`; in its closing entry (phase 6): `{7: flags}` (below) | |
| 1.4 | With phase 1: 1 self test, 4 washing the mop before or between passes. 2 came three times, each right after the self-test entry of a Freo Mind job; its meaning is not known | 1 and 4 confirmed |
| 1.5 | With phase 6, how the job ended: **1 completed, 7 ended by a fault, 9 ended by the user** | Confirmed |
| 1.6 | The fault block ([Faults](#faults-on-one-cx7)) | Confirmed |
| 1.7 | 1 = this message opens a new row | Matched by position |
| 1.8 | Number of the row. A cleaning job started again at 1; the dock actions and the cruise that followed a job went on counting from its last row, except once after a job that a fault had ended (row 1 again) | Matched by position |

Status values in phase 4 (1.3.1):

| Value | The app shows | How sure |
|---|---|---|
| 1 | A new row: a room, a drawn zone or a round begins (with the work block) | Confirmed 2026-11-17 |
| 2 | Nothing of its own: the room, zone or step is finished (with the work block) | Confirmed 2026-11-17 |
| 3 | "Mop rewashing in progress" (the drive back to wash) | Confirmed |
| 4 | "Mop washing with hot water" | Confirmed |
| 6 | A wash begins after `supply/wash_and_dry_mop` | Seen with both such commands |
| 9 | Paused | Confirmed |
| 11 | Recall: the drive home when the work is done | Confirmed |
| 13 | Resumed | Confirmed |
| 14 | "Charging in progress"; "Low battery. The robot started to return for charging" | Confirmed |
| 16 | Sent on leaving the dock | Confirmed |
| 17 | Nothing of its own seen. It came in the same message as the start of a Freo Mind vacuum row (three times, 2026-11-13) | Matched by timing |
| 32 | "Smart cleaning strategy switching", a line in the room's row of a Freo Mind job | Confirmed: read off the app right after one entry; four entries, four lines in the app's detail view |
| 20 | "Intensive Corner Cleaning" | Matched by timing; it came together with 22 each time |
| 21 | "Carpet Detection and Cleaning" | Confirmed |
| 22 | Not identified. It came three times, each in the message in which a mopping row began, together with 20; three other mopping rows began without it (2026-11-13) | Open ([Part 2](#part-2-open-questions)) |
| 23 | A fault, with the block in 1.6 | Confirmed |
| 28 | Stopped after a fault; "Mop washing paused" | Matched by timing |

**The work block marks every room and every drawn zone with a start and an end entry.**

```
start  {1: {1: <time>, 2: 4, 3: {1: 1, 2: {1: <zone type>, 2: <id>, 3: 1, 4: <work>}}, 7: 1, 8: <row>}}
end    {1: {1: <time>, 2: 4, 3: {1: 2, 2: {1: <zone type>, 2: <id>, 3: 2, 4: <work>}}, 8: <row>}}

0a1e08c6f489b4b694bdf41810041a0c08011208080110041801200238014003     room 4 begins   (2026-11-17 15:10:34)
0a1c08da889caa9398bdf41810041a0c0802120808011004180220024003         room 4 is done  (15:12:42)
0a1e08d384c5dccbfcbdf41810041a0c08011208080210011801200238014002     zone 1 begins   (16:10:13)
0a1c08fbf2c5fbaefebdf41810041a0c0802120808021001180220024002         zone 1 is done  (16:11:14)
```

Zone type and id are those of the start command: 1 and the room id for a room, 2 and the zone's id
for a drawn zone (the app's "Area1"). `<work>` (1.3.2.4) is 2 vacuuming, 3 mopping, 4 both
(confirmed). 1.3.2.3 is the round: 1 in a room's first start entry, 2 in the start entry the app shows as
"Round 2 clean"; an end entry carries the number of the round that would follow. Seen the
same way over the cloud push and in the local `info/get_clean_time_line` answer. Exceptions: an end
entry also closes a room when the job is ended in it, and came once without a start entry (a job
ended during the self test); four end entries with zone type 2 and no id came without a start
entry in a Freo Mind job with no drawn zone, at its spill stops (2026-11-13 09:34 to 09:38); and
on a mopping row an entry with status 2 also came each time the robot broke off to rewash the mop
(three times in one row on 2026-11-13, with 1.3.2.3 still at the start entry's value), so that
only the last one, with 1.3.2.3 one higher, ended the room.

With "Freo Mind" on, a room's first row of each kind of work also carries a **strategy card** in
1.3.5, which the app shows as the room's card: 1.3.5.1 floor (1 wood, 2 tile, the map's own
numbers; "Tile" read off the app's card), 1.3.5.4 suction (4 = "Max";
confirmed), 1.3.5.5 and 1.3.5.6 mop humidity and downward pressure in an order not settled
(1 = "Slightly dry" / "Soft press", 2 = "Standard" / "Hard press"), and 1.3.5.3 and 1.3.5.7 on a
room's first vacuum row, which are not identified. A vacuum-only
card has 1 and 4 only. A job's first entry (phase 1, the self test) carries flags in 1.3.6 (the
app's "Strategy"; field 5 set = "Dynamic mop washing with hot water", confirmed; 1, 3, 4 are auto
adjustment, space perception and path planning in an order not settled), and its closing entry
(phase 6) carries flags in 1.3.7 (the app's "Execute"; field 4 set = "Mop Drying", confirmed; 1, 2,
5 are disinfection of the robot's dust bin, UV disinfection of the dock's dust bag and dock
self-cleaning in an order not settled). Each is a message whose fields are set to 1, not a list of
values; both were seen in three jobs.

Outside cleaning jobs: `{2: 9, 7: 1}` when the dock empties the dust bin (at a job's start and
after `supply/dust_gathering`); `{2: 1, 4: 1, 7: 1}` and `{2: 4, 3: {1: 16}}` at the start of a
cruise as at the start of a cleaning job. The cruise seen got no closing entry.

#### Faults on one CX7

A fault is a block `{1: code, 2: 2, 3: text}`. The text is UTF-8 with Chinese labels: code, level,
domain, node, cause.  It appears in two places at once:

- **`robot_base_status` field 1**, for 2 to 10 s (eight sightings). Field 1 is present and empty at all other
  times.
- **The timeline's 1.6**: with status 23 in phase 4 (the lift in a cleaning job, the four
  `0x02310001` faults), or as an entry of phase 5 (the empty water tank in a cleaning job, the lift
  in the cruise). Status 28 followed within 10 s. Where the fault ended the job, the closing
  entry with **1.5 = 7** and the block repeated came in between (four of four). The second
  empty-tank fault of 2026-11-13 showed in field 1 only: no timeline entry came with it.

| Code | The robot's text | The app showed | What it was, and what followed |
|---|---|---|---|
| `0x01010035` (16842805) | Level Error; dock; dock driver board MCU; "station clean water tank is empty when washing mop" | "(2006) Water outlet error of the clean water tank. Please check if there's water in the tank." and "Mop washing paused" | The clean-water tank was empty. The job waited with 3.2 = 1. A first `task/resume` brought the same fault back 8 s later; a second, after a refill, continued it (2026-11-13) |
| `0x02310001` (36765697) | Level Error; robot, perception application; main control board, perception node; "Robot Perception System Error!" | A request to restart the robot or contact customer service | Ended the job (1.5 = 7); the robot went to standby where it stood. Seen four times, all on 2026-11-13 |
| `0x02310031` (36765745) | Level Error; robot, perception application; main control board, perception node; "robot hangs up in the air" | "(1017) The robot is suspended. Please restart it in an unobstructed location." with "Issue resolved. Continue task." | The robot was lifted off the floor. The job was held, not ended; `task/resume` continued it (2026-11-17, twice: in a cleaning job and in a cruise). The cleaning job closed with 1.5 = 1; the cruise went on and got no closing entry and no status 13 |

The app's four-digit numbers are its own.
The task record the app fetches from Narwal's server carries the same number in `error_code` for a
job a fault ended (36765697), and 0 for the job that was lifted and resumed
([CLOUD-API.md](CLOUD-API.md)). A brief lift during the cruise raised no fault at all (seen once).

##### The fault over the local socket

**The same block over port 9002 (2026-11-17).** A
two-room vacuum job was running; the robot was lifted and held. `status/get_device_base_status`,
polled every 5 s, answered with field 1 filled twice:

```
local 15:10:54  field 1 empty                                3 = {1: 2, 4: 3}         vacuuming
local 15:10:59  field 1 = {1: 36765745, 2: 2, 3: <text>}     3 = {1: 2, 4: 3}
local 15:11:04  the same block                               3 = {1: 2, 2: 1, 4: 3}   3.2 = 1 while it waits
local 15:11:09  field 1 empty                                3 = {1: 2, 2: 1, 4: 3}
local 15:11:14  field 1 empty                                3 = {1: 2, 4: 3}         after "Continue task"
field 1:  08b180c411 1002 1ab401 0ae99499e8afafe7a0813a30783032333130303331…   ("错误码:0x02310031 … 原因:robot hangs up in the air")
```

The code is `0x02310031` (36765745), the robot's text "robot hangs up in the air", the app's
message "(1017) The robot is suspended. Please restart it in an unobstructed location." The cloud's
`robot_base_status` showed the same block from 15:10:59 to 15:11:08. Whole answers and the text
are in [captures §2](CAPTURES-CX7-2026-11.md). Three things follow:

- **The block stood for about 10 s here, and a 5 s poll caught it twice. That was luck.** In the
  eight sightings on the cloud it stood between 2 and 10 s. The 5 s local poll caught one of the two it could have
  seen: it missed the 2 s one in the cruise. A client that polls should take the fault from the
  timeline instead (`info/get_clean_time_line`, below), where it stays.
- **Unlike `0x02310001` this fault did not end the job.** 3.1 stayed 2 and there was no closing
  entry. The app's "Issue resolved. Continue task." sent `task/resume` with an empty body
  (15:11:13, answered `08 01`), and the robot went on.
- **The job then closed with end reason 1**, a normal end, although a fault and a resume lay in
  between (15:14:17, `{2: 6, 5: 1}`). The end reason alone does not say that a job ran clean.

On the timeline the lift left three entries, the same over the cloud push and in the local
`info/get_clean_time_line` answer: 15:10:58 status 23 with the block in 1.6, 15:11:08 status 28
(stopped), 15:11:13 status 13 (resumed). The same fault during a cruise came as an entry of phase 5
(`{2: 5, 6: <block>}`) followed by status 28. All fault codes met, and the timeline's values, are
[above](#faults-on-one-cx7). Seen locally: this one fault, once (and missed once, in the cruise).
The fault of a job that ends with `1.5 = 7` was not repeated locally (it has not occurred since
2026-11-13).

#### The timeline over the local socket

`info/get_clean_time_line`, polled over port 9002 through the jobs of 2026-11-17
([captures §2.4](CAPTURES-CX7-2026-11.md)):

- **Room by room.** The start and end entries of the
  [work block](#statustime_line_status-on-one-cx7) came entry for entry in the local answer as on
  the cloud push. In a two-room job: Hallway 15:10:34 to 15:12:42, Toilet 15:12:42 to 15:13:50.
  On these vacuum jobs, polling it told which room was being cleaned and which were done, without
  `working_status`; on a mopping row an end entry also comes at each rewash (above), and no
  mopping job was polled locally.
- The answer grows during the job: 4 bytes before the start (`08 01 12 00`), then 42, 94, 263, 303,
  365, 415 and 437 bytes with 12 entries at the end. The list is not cleared when the job ends: it
  went on growing through the dock actions and the cruise that followed (455, 475, 515, 535, 721
  bytes) and started again at 44 bytes at 16:10:11, with the next cleaning job.
- A fault that was resumed stays in the list (status 23 with the block, 28, 13), although the
  closing entry says 1.

### 5. Consumables and station fields

This bears on [#79](https://github.com/sjmotew/NarwalIntegration/issues/79).

On this unit the hours and bars on the app's "Accessory Management" page came from a web call to
Narwal's server, made when the page opens (2026-11-16; [CLOUD-API.md](CLOUD-API.md)); the robot was
asked `consumable/get_consumable_info` at each opening of the app, after the restart, after jobs
and after a reset, never for that page, and answered `0a 00` every time. No robot-side source for
the remaining life was seen.

**`consumable/reset_consumable_info`** as the app sent it for "Replaced (timer reset)" on the part
"Replaceable insert bin" (2026-11-16, seen once; the app then said "Reset
successfully" and showed the full 2,160 h):

```
0a 03 12 01 18      {1: {2: [24]}}        answer: 08 01
```

24 is `ConsumableReplaceItem` 24, inner dust box, in a packed list in field 2. By the same layout a
maintain item would go in field 1; the app was never seen to send one, since on the parts opened
only the replacement side has a reset button.

**What this unit sent in the station and consumable fields of `robot_base_status`** (all the cloud
recordings of 2026-11-13 to 2026-11-17, 80,849 messages, overlaps between recordings counted once).
Observations only; they bear on the open questions in PROTOCOL.md §11 without settling them.

| Field | Seen |
|---|---|
| 20 | `1` always, except `2` on 2026-11-13 from 16:06:41, robot off the dock: the last message with 2 came at 16:06:56, no status arrived for the next 31 s, and at 16:07:27 it read 1 again. Field 25.2 held `{1: 1, 2: 33685554}` (`0x02020032`) in the same messages, and field 3.3 read 4 in all but the first two of them. This is the dust box state of PROTOCOL.md §7: the owner took the dust bin out to empty it that afternoon |
| 21 | **Absent** from every message |
| 23 | `1` always, except `2` twice on 2026-11-13 (13:43:48 to 13:43:51 and 13:52:58 to 13:53:01): the clean-water tank was empty, both times. Field 25.5 held `{1: 1, 2: 16842805}` (`0x01010035`, the code of the fault block that field 1 carried in the same seconds) |
| 24 | The sewage tank state of PROTOCOL.md §7 (2 = full or removed). `1` in all but two messages: `2` at 14:29:59 on 2026-11-13, during the owner's refill of the clean-water tank (the job was resumed 90 s later); field 25.6 held `{1: 1, 2: 16842806}` (`0x01010036`) in one of the two |
| 25 | `{2: '', 3: '', 4: '', 5: '', 6: ''}` (`12001a0022002a003200`) except in the three cases above |
| 26 | Present during jobs and following the job's suction: 1, 2, 3, 4 all seen; absent at times on the dock |
| 29 | The active mop humidity of PROTOCOL.md §7: 1, 2, 3 on 2026-11-13, the day with the mopping jobs; absent on the other days, which had none |
| 35 | Present in all but 6 messages. A float that only fell: 17.46 on the morning of 2026-11-13, 8.56 on the afternoon of 2026-11-17. It stepped down at the six dust emptyings recorded, by 0.02 to 3.49, and by 0.667 at 13:34:30 on both 2026-11-13 and 2026-11-17; between recordings it fell by 0.667 over one day and by 1.333 over two. 0.667 a day is 100 in 150 days; a daily step fits all of that, and was seen happening on those two days only |
| 36 | `1786307669` in every message (2026-08-09 20:34:29 UTC). Nothing was reset on the station bag during the recordings |
| 38 | `100` in every message |
| 39 | `3` in every message |
| 41 | `100` in every message. No heavy-duty detergent cartridge is installed on this dock (the app: "Not installed") |
| 47 | **Absent** from every message, docked or not, charging or full |

So here field 23 = 2 did mean "clean-water tank needs attention" both times it appeared, field 20 = 2
and field 24 = 2 each came once with a status code of their own, field 35 behaves like a wear figure
for the station bag, and fields 38, 39 and 41 never moved in five days. Field 41 reading 100 with no
cartridge installed does not fit "detergent remaining". The battery was not at 100 % for most of 2026-11-13 while 38
read 100, which does not fit a battery reading either; "design capacity" is not ruled out.

### 6. The map, and what is cloud-only

This unit's map was taken apart field by field, grid included, and every tool of the app's map
editor was captured as a `map/operation` message: see [MAP-FORMAT.md](MAP-FORMAT.md). It differs
from the tables in PROTOCOL.md §8 in a few places (units, 2.17, 2.26, 2.32 type 14, 2.33, room
field 4); those are set out there, as one robot's observation.

On this unit these things the app does were web calls to Narwal's own servers, with **no command to the robot on any subscribed topic** (opening a
job's report also sent `map/enable_temp_map`, a read, over the broker). They are
documented in [CLOUD-API.md](CLOUD-API.md):

| What | Seen |
|---|---|
| Schedules, cleaning and cruise: add, change, enable, delete | Web only. A scheduled cruise then started with no start command on the cloud path |
| Consumables: hours left and the bars on the "Accessory Management" page | Web only. The reset is a robot command ([section 5](#5-consumables-and-station-fields)) |
| Task records, the cleaning report, the "History" statistics | Web only |
| Device location, device sharing, privacy policies, "Device Log Upload" | Web only; the last is written to a server-side "device shadow" |
| Siri shortcuts ("Third-party Control") | Web only, stored per phone: the shortcut list went to Narwal's own server. The Alibaba IoT hosts the app contacts were not read |
| Live video and talk | Set up by web calls; the stream is not on these topics. The robot reports `status/streaming_info` meanwhile |
| "Area Unit" (m², ft², Ping) | Kept in the app; nothing sent to the robot or to an app service |

## Part 2. Open questions

What this unit's recordings raise and do not answer. Nothing in Part 1 depends on any of it.

**Status**

- **Whether CX7s differ in this message:** the one described in PROTOCOL.md §7 read
  `{1: 19, 18: 1}` through 40 s of polling while it drove home; this one followed every change
  through days of recording. One short observation stands against a long one.
- **3.3 in standby:** values 1, 2, 4 and 6 are described by when they appeared; what each means is
  not known.
- **3.7 = 8 with 3.14 = 6** (while a spill was treated) and **3.7 = 11** (one message): not
  identified.
- **Field 46:** what stage 8 stands for.
- **Fields 38, 39 and 41** never moved (100, 3, 100).

**Commands**

- **`task/force_end`:** what the two numbers in field 2 of the hold-to-end form `{2: [1, 2]}`
  mean.
- **What starts a cruise.** The one seen was started by a schedule, with no start message on any
  subscribed topic.
- **Manual driving.** Entering it is `telecontrol/set_manual_control_mode`, known from the app's
  own request log; how the stick movements travel was not seen. The phone's traffic in that time
  was the video channel, busy in both directions.
- **`config/set` over the local socket** was never tried; nor whether the robot would accept
  `/config/volume/set`, which the app never sent.
- **Whether the local socket broadcasts** anything on this unit: the poller opened one connection
  per request and never listened.

**Timeline and progress**

- **Status 22** (three times, each as a mopping row began; three other mopping rows began
  without it), and **1.4 = 2** (three times, after the self
  test of Freo Mind jobs).
- **The strategy card:** which of 1.3.5.5 and 1.3.5.6 is humidity and which pressure; what 1.3.5.3
  and 1.3.5.7 are; and the order of the flags in 1.3.6 and 1.3.7.
- **`status/streaming_info`:** the meaning of its five shapes.

**The clean command**

- **The numbers behind the enum names** in the app's schedule call: `CLEAN_MODE_SWEEP_MOP_SYNC` = 4
  and `…_NORMAL` = 2 are matched by the app's labels only.

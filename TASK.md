The goal is to create a CLI scheduling application `schedule` that attempts to find the best time for a meeting.

## Input

The input is a TOML file read from stdin:

```toml
[meeting]
name = "Discuss Rust"
duration = "1h" # a positive multiple of 15 minutes: "15min", "30min", "45min", "1h", "1h15min", "2h", ...

[[participant]]
name = "Niko"
email = "rust@nikomatsakis.com" # opaque string, not validated
time_zone = "America/New_York"  # IANA time zone name; applies to all of this participant's windows
available = [
    # date is DD.MM.YYYY; leading zeros are optional ("01.03.2026" and "1.3.2026" are both accepted)
    # times are 24 hour HH:MM in the participant's time zone
    # start_time is inclusive, end_time is exclusive: 09:00-11:00 fits a 1h meeting at 10:00 but not at 10:15
    { date = "01.03.2026", start_time = "09:00", end_time = "11:00" },
]
```

Rules:

- A window must have `end_time` after `start_time` on the same date (windows do not cross midnight).
- A participant's windows are unioned: overlapping or adjacent windows merge, so 09:00-10:00 and 10:00-11:00 fit a 1h meeting at 09:30.
- A participant with an empty `available` list is never available.
- Each `[[participant]]` entry is a separate participant; entries with the same name or email are not detected or merged.
- All participants are optional; there is no notion of a required attendee.

## Candidate meetings

- Meetings start on 15 minute boundaries (:00, :15, :30, :45) in UTC.
- A participant can attend a meeting if the whole meeting, `[start, start + duration)`, lies inside their unioned availability.
- A candidate is valid if at least one participant can attend.

## Choosing options

The output is every option in a set of non-overlapping candidates, chosen greedily in this order of preference:

1. more attendees first;
2. then by start minute: :00, then :30, then :15, then :45;
3. then earlier time of day (09:00 before 10:00);
4. then earlier date.

Walk the candidates in that order and keep each one that does not overlap an option already kept.
Preferring :00 and :30 starts removes most near-duplicates (09:00, 09:15, 09:30 for the same attendees).

## Output

CSV on stdout with a header row and three columns:

```csv
time,names,emails
2026-03-01T14:00Z,Niko;Alice,rust@nikomatsakis.com;alice@example.com
```

- `time` is the meeting start in UTC, ISO 8601 (`YYYY-MM-DDTHH:MMZ`).
- `names` and `emails` list the attendees separated by `;`, in input order, with the two columns in the same order.
- Rows are in the preference order above.
- If no candidate is valid, only the header row is printed.

## Errors

Malformed input (invalid TOML, unknown time zone, bad date or time, a duration that is not a multiple of 15 minutes, `end_time` not after `start_time`) prints an error naming the participant and the field, and exits with a non-zero status.

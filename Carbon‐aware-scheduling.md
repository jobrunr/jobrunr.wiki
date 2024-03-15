# 2024-03-15
User gives 2 java `Instant` objects: the start and the deadline.  
We schedule the job from start until deadline at the time with the lowest carbon footprint.

Rules:
1. If current time >= deadline, schedule immediately
1. If start < now, then start = now
1. If we don't have day-ahead prices, wait until deadline because they might become available in the meantime. Worst case scenario we schedule at deadline.
1. If the max hour we have in our data is before current time, then wait. Prices might became available later
1. Schedule Job at ideal time



# 2024-03-13

User gives a java `Instant`: the deadline. So, we schedule the job from now until deadline at the time with the lowest carbon footprint.

The rules for carbon-aware scheduling, ordered from highest priority to lowest, are:
1. If current time >= deadline, schedule immediately
1. If we don't have day-ahead prices, wait until deadline because they might become available in the meantime. Worst case scenario we schedule at deadline.
1. If the max hour we have in our data is before current time, then wait. Prices might became available later
1. If Sunday is in deadline, see diagram 1 below
1. If Saturday is in deadline, see diagram 1 below
1. Schedule Job at ideal time

**Diagram 1**  

```mermaid
flowchart TD
    hasSunData{has data ?}
    schedule(Schedule at
     best hour)
    Sunday{is Sunday 
    included?} -->|Yes| hasSunData
    hasSunData -->|Yes| schedule
    hasSunData -->|No| Saturday3pm

    Saturday3pm{is today=Saturday 
    and hour>3pm ?}

    Saturday3pm -->|Yes| sunNoDataBecauseError
    sunNoDataBecauseError(Schedule at
     best hour)

    Saturday3pm -->|No| wait

    Saturday{is Saturday 
    included ?}
    Sunday -->|No| Saturday
    
    Saturday --> |No| scheduleSaturdayNotIncluded
    Saturday --> |Yes| SaturdayHasData

    scheduleSaturday(Schedule
    at best hour)
    scheduleSaturdayNotIncluded(Schedule
    at best hour)
    SaturdayHasData{has data?}

    SaturdayHasData -->|No| wait
    SaturdayHasData -->|Yes| scheduleSaturday
```

Note: the rule you see on the diagram "current hour>3pm" is specific for the data provider "ENTSO-E", as the forecasted energy prices are usually available at 1pm CET time. If more providers are added, this needs modification.
# Commands Help

You can call these commands by doing `.[command] [options...]`, 

*future: or by typing `/` and seeing the available commands.*

## Mentor Commands

### `.select / .track`

Select a "new" track to create a 1-1 call with. Use this to switch the field you are calling in (e.g. Frontend -> Infra).

### `.extend [time] / .time [time]`

Extend the time by [time] minutes. If [time] is not specified, the timer will be extended by a default of **7** minutes.

### `.next / .mentee` - Next mentee

Moves the next mentee in line to your call.

### `.kick / .remove / .boot`

Removes the current mentee in your call.

## Admin Commands

These commands require a role with the "Administrator" permission.

### `.ban [user] [reason] [days]`

Bans a user for a specified reason. The optional parameter [days] specifies whether to delete messages from this user
from the past [days] days.

Recommendation: use the slash command (`/ban`) since this allows the reason to have spaces.

### `.new-track [category] / .add-track [category]`

Makes a new track with name [category]. 

### `.remove-track [category] / .delete-track [category]`

Removes a track with name [category].

### `.set-feedback [feedback]`

Set the feedback message shown to mentees. Use [user] to denote the username of the mentee.

(In the future, **you need to use the slash command for this, or the feedback cannot be multiple words long.**)

### `.view-feedback`

View the feedback message shown to mentees. Calling this will cause the bot to DM you the feedback message sent to mentees.

(Note: this is not currently available in the bot.)

### `.set-timer [timer] / .new-timer [timer]`

Sets a new default duration (in minutes) for critiques. This must be between 5 and 100 minutes.

### `.toggle-watch / .display-line`

Toggles whether to update the waiting room info.


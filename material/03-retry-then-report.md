# Retry once, then report

Not every failure is final. A timeout or a transient 5xx is worth one more attempt.
A 404, a bad request, or an auth error is not, retrying changes nothing.

The rule of thumb: retry once when the error looks transient; otherwise report it
straight away. Never loop. Three identical failures in a row means the tool is not going
to work, and burning more calls just delays telling your owner the truth.

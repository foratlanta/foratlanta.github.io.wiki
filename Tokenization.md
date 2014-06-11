In it's strictest sense, [Tokenization](http://en.wikipedia.org/wiki/Tokenization_(data_security)) is used to make sensitive data safe to use in software. In our case, this means removing all special characters (%, ", ', $, etc.), converting all letters to lower case, and replacing all spaces with an underscore `_`.

### Examples
- "Emergency Response EMS" becomes "emergency_response_ems"
- "% Completed within timeframe" becomes "percent_completed_within_timeframe"
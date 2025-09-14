## TO-DO

* Default for retry is infinity, which isn't good, results in infinite retry on bad connections, hidden. I should change the default to 5, and use exponential delay.
* Check out why I am not getting errors inside retry->error as expected. Only the first time it is reported, and that's it. I was expecting it to be the other way round.
* Consider adding keep-options detail into the main page.


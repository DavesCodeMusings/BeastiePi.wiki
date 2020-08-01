# Monit

Monit is a system monitoring tool. It's easily installed with pkg. The [Monit home page](https://www.mmonit.com/monit/) explains what it does and how it works.

## Installing and customizing for Rpi


## Command-line operation

Besides the web interface, there is a command-line option for getting status. The command is simply, `monit status <service>` or `monit summary <service>` where <service> is the name of something being monitored.

For example, `monit summary ntpd` gives the following output:

`ntpd OK Process`

Actually, it's a little fancier than that in real life, with headings and line-drawing characters to create a nice formatted output and the OK status shown in green. The sample above looks more like monit with the -B option, for batch mode. Batch mode gets rid of the line-drawing characters and text colors and give a very basic output.

Using `monit status <service>` gives almost two dozen lines of detailed information about the service. It's all nicely formatted in a human-readable table.

But, what about machine readable?

## Getting JSON output

The output of `monit status <service>` is a two column table, in a key/value sort of format, with lines like `status OK` and `pid 1234`. If this doesn't just scream JSON, then what does?

The problem is, the output is formatted for humans. The key part starts in column 3 and goes up to column 31. The value part starts in column 32 and goes to the end.
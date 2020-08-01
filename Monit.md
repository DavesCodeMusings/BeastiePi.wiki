# Monit

Monit is a system monitoring tool. It's easily installed with pkg. The [Monit home page](https://www.mmonit.com/monit/) explains what it does and how it works.

## Installing and customizing for Rpi

Monit is extremely easy to get configured and running. The web page brags that it can be done in 15 minutes. They're not kidding.

Here's how to do it:
* `pkg install -y monit`
* `cd /usr/local/etc`
* `sed -e 's|^#  include /etc/monit.d/\*|include /usr/local/etc/monit.d/\*.conf|' monitrc.sample >monitrc`
* `sysrc monit_enable="YES"`

You could start the service now and it would give information about the host its running on. Try it with `monit status <hostname>`. But, it's much better when there are some services to monitor as well. That was the whole point of the sed script `s|^#  include /etc/monit.d/\*|include /usr/local/etc/monit.d/\*.conf|`

Here's an explanation of the sed script:
* First, monit needs a monitrc file for it's configuration. By using monitrc.sample as the input to sed and directing the output to monitrc (the `monitrc.sample >monitrc` part at the end) we are copying monitrc.sample to monitrc. But, there are some edits in the process.
* Next, the sed substitution command (`s|^#  include /etc/monit.d/\*|include /usr/local/etc/monit.d/\*.conf|`) edits the line `# include /etc/monit.d/*` and turns it into `include /usr/local/etc/monit.d/*.conf`.

What we get in the end is the sample config file with the include line (toward the end of the file) uncommented and pointing to `/usr/local/etc/monit.d/*.conf`. It works like any other *.d type file you've encountered in unix. Put a file with a .conf extension in the directory and it's read into the configuration as if it were part of monitrc.

This lets us do things like this:

`mkdir /usr/local/etc/monit.d`

`cat << EOF >/usr/local/etc/monit.d/ntpd.conf`

`check process ntpd with match ntpd`

`start program "/usr/sbin/service ntpd start"`

`stop program "/usr/sbin/service ntpd stop"`

`EOF`

## Command-line operation

Besides the web interface, there is a command-line option for getting status. The command is simply, `monit status <service>` or `monit summary <service>` where <service> is the name of something being monitored.

For example, `monit summary ntpd` gives the following output:

`ntpd OK Process`

Actually, it's a little fancier than that in real life, with headings and line-drawing characters to create a nice formatted output and the OK status shown in green. The sample above looks more like monit with the -B option, for batch mode. Batch mode gets rid of the line-drawing characters and text colors and give a very basic output.

Using `monit status <service>` gives almost two dozen lines of detailed information about the service. It's all nicely formatted in a human-readable table.

But, what about machine readable?

## Getting JSON output

The output of `monit status <service>` is a two column table, in a key/value sort of format, with lines like `status OK` and `pid 1234`. If this doesn't just scream JSON, then what does?

The problem is, the output is formatted for humans. The key part starts in column 3 and goes up to column 31. The value part starts in column 32 and goes to the end. Awk is a good solution for this, but it's a little more involved than the typical `{ printf "$1 : $2" }`, because of the fact that both the key and the value can have spaces.

Here's what I came up with:

`monit -B status ntpd | awk -F'  ' 'BEGIN { printf "{" } { if ($2) { printf "%s  \"%s\": \"%s\"", (++count==1)?"\n":",\n", $2, substr($0, 32) } } END { print "\n}" }'`

Here's the explanation:
* First of all, there are two spaces for the field separator (the blank space between the single quotes after the `awk -F`.) This gets compressed down to a single space on this web page, so be careful about that. Two spaces are what you need. That's because the key part of the key/value pair is preceded by two spaces. It appears to awk as the second field, $2.
* Next, the `substr($0, 32)` captures the value part of the key/value pair. This command basically says, take the entire line ($0) but only from character 32 to the end.
* The rest of the awk processing is used to give JSON formatted output. The `BEGIN` section prints the opening bracket, and `END` prints the closing bracket. In between, `printf` statement outputs three strings. The first is either an newline or a comma followed by a newline. The newline preceeds the line rather than trailing. (e.g. `printf "\nOutput"` rather than printf "Output\n"`. The `(++count==1)?"\n":",\n"` makes sure there is no comma preceeding the first line.

Replace ntpd with any service configured in Monit and the output is a nice, JSONified version of its status.

Awk is an amazing tool.

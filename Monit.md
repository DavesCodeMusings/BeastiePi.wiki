# Monit

Monit is a system monitoring tool. It's easily installed with pkg. The [Monit home page](https://www.mmonit.com/monit/) explains what it does and how it works.

## Installing and customizing for Rpi

Monit is extremely easy to get configured and running. The home page brags that it can be done in 15 minutes. They're not kidding.

Here's how to do it:
```
pkg install -y monit
cd /usr/local/etc
sed -e 's|^#  include /etc/monit.d/\*|include /usr/local/etc/monit.d/\*.conf|' monitrc.sample >monitrc
sysrc monit_enable="YES"
service monit start
```

Try the command `monit status` and you'll get a dozen or so lines of detail about the local host. Here's what it looks like on my test system, a Raspberry Pi running FreeBSD:

```
Monit 5.27.0 uptime: 8h 19m

System 'beastie'
  status                       OK
  monitoring status            Monitored
  monitoring mode              active
  on reboot                    start
  load average                 [0.01] [0.00] [0.00]
  cpu                          0.1%usr 0.1%sys 0.0%nice 0.2%hardirq
  memory usage                 137.4 MB [14.7%]
  swap usage                   0 B [0.0%]
  uptime                       5d 4h 40m
  boot time                    Mon, 27 Jul 2020 00:09:30
  filedescriptors              181 [0.6% of 29889 limit]
  data collected               Sat, 01 Aug 2020 04:49:14
```

Not bad for only five commands. But, it's much better when there are some services to monitor as well. That was the whole point of the sed script `s|^#  include /etc/monit.d/\*|include /usr/local/etc/monit.d/\*.conf|`.

Here's an explanation of the sed script:
* monit needs a monitrc file for it's configuration. By using monitrc.sample as the input to sed and directing the output to monitrc (the `monitrc.sample >monitrc` part at the end) we are essentially copying monitrc.sample to monitrc. But, there are some edits in the process.
* The sed substitution command (`s|^#  include /etc/monit.d/\*|include /usr/local/etc/monit.d/\*.conf|`) edits the line `# include /etc/monit.d/*` and turns it into `include /usr/local/etc/monit.d/*.conf`.

What we get in the end is the sample config file with the include line (toward the end of the file) uncommented and pointing to `/usr/local/etc/monit.d/*.conf`. monit.d works like any other *.d type file you've encountered in unix. Put a file with a .conf extension in the directory and it's read into the configuration as if it were part of monitrc.

This lets us do things like this:

```
mkdir /usr/local/etc/monit.d
cat << EOF >/usr/local/etc/monit.d/ntpd.conf
check process ntpd with match ntpd
start program "/usr/sbin/service ntpd start"
stop program "/usr/sbin/service ntpd stop"
if failed port 123 type udp then restart
EOF

service monit reload
```

Now monit is keeping track of the ntpd time sync service in addition to the local host. The command `monit status ntpd` will show the status of the time sync service.

Has it been fifteen minutes yet?

Keep adding services, each in its own .conf file, until you've got everything covered. There are plenty of examples on the [Monit wiki](https://mmonit.com/wiki/Monit/ConfigurationExamples)

## Web Server

Besides the command-line interface there is also a web server. It's easy to enable. Just edit monitrc. Look for the line `allow localhost`. Right under it, put a line with `allow <cidr_network_address>` where <cidr_network_address> is something like '192.168.1.0/24'. This will open up the web interface to the entire network range. Be careful, since it is possible to stop and start services from the interface and the default password is trivial to guess.

To make the web server more secure there is the possibility for encrypting traffic with a certificate.

(Coming soon, self signed cert.)

The web-enabled monit is handy, but it's got a face that only a mother could love. With that thought in mind, let's turn back to the command-line operation of monit, particularly the nice table of output given by the `monit status [service]` command.

The output of `monit status [service]` is a two column table, in a key/value format, with lines like `status OK` and `pid 1234`. If this doesn't just scream JSON, I don't know what does.

If monit can output JSON, then a little Node.js web server could be constructed to run the `monit status` commands and format the output in any number of HTML5/CSS formats. 

## Getting JSON output

The problem is, the output of `monit status` is formatted for humans. The key part starts in column 3 and goes up to column 31. The value part starts in column 32 and goes to the end. Awk is a good solution for this, but it's a little more involved than the typical `{ printf "$1 : $2" }`, because of the fact that both the key and the value can have spaces.

Here's what I came up with:

```
monit -B status ntpd | awk -F'  ' 'BEGIN { printf "{" } { if ($2) { printf "%s  \"%s\": \"%s\"", (++count==1)?"\n":",\n", $2, substr($0, 32) } } END { print "\n}" }'
```

Here's the explanation:
* First of all, monit is being run in batch mode, with the -B option. This gets rid of any line drawing characters and text colors to output straight ascii. 
* Secondly, there are two spaces for the field separator (the blank space between the single quotes after the `awk -F`.) This might get compressed down to look like a single space in a web browser, so be careful about that. Two spaces are what you need. That's because the key part of the key/value pair is preceded by an indent of two spaces. It appears to awk as the second field, $2.
* Next, `if ($2)` ensures that only lines with a key get printed. Blank lines and lines that are not indented with two-spaces get skipped.
* Next, the `substr($0, 32)` captures the value part of the key/value pair. This command basically says, take the entire line ($0) but only from character 32 to the end.
* The rest of the awk processing is used to give JSON formatted output. The `BEGIN` section prints the opening bracket, and `END` prints the closing bracket. In between, `printf` statement outputs three strings. The first is either an newline or a comma followed by a newline. The newline preceeds the line rather than trailing. (e.g. `printf "\nOutput"` rather than `printf "Output\n"`. The `(++count==1)?"\n":",\n"` ternary operator makes sure there is no comma preceeding the first line.

`monit status ntpd` piped through the awk program gives the following output (which actually looks much better with line-breaks intact):

```
{
  "status": "OK",
  "monitoring status": "Monitored",
  "monitoring mode": "active",
  "on reboot": "start",
  "pid": "3567",
  "parent pid": "1",
  "uid": "123",
  "effective uid": "123",
  "gid": "123",
  "uptime": "5d 1h 10m",
  "threads": "1",
  "children": "0",
  "cpu": "0.0%",
  "cpu total": "0.0%",
  "memory": "1.2% [10.8 MB]",
  "memory total": "1.2% [10.8 MB]",
  "disk read operations": "0.0 reads/s [1 reads total]",
  "disk write operations": "0.0 writes/s [0 writes total]",
  "port response time": "1.242 s to localhost:123 type UDP/IP protocol DEFAULT",
  "data collected": "Sat, 01 Aug 2020 04:19:21"
}
```

Replace ntpd with any service configured in Monit and the output is a nice, JSONified version of its status. Awk is an amazing tool.

The script could be modified to take the entire output of all monitored components (using the `monit status` command) and format it in JSON. The trick will be recognizing the headings like `Process 'ntpd'` and `Filesystem 'rootfs'` for example, and using that (or some component of it) as the name of the JSON object.

But, it's perhaps easier to consider using the summary (`monit -B summary`) for a high-level look at all monitored services and then using the status (`monit -B status <service_name>`) to look at the details of a particular monitored service.

### JSON Summary

Let's see what it takes to get a JSON summary of all services on the host. Take the following output from `monit -B summary` as a starting point:

```
Monit 5.27.0 uptime: 7h 59m
 Service Name                     Status                      Type
 beastie                          OK                          System
 weenas_api                       Not Monitored               Process
 sshd                             OK                          Process
 smbd                             OK                          Process
 ntpd                             OK                          Process
 nmbd                             OK                          Process
 rootfs                           OK                          Filesystem
 homefs                           OK                          Filesystem
```

A Simple `monit -B summary | awk '{ print $1, $2 }'` actually does a pretty decent job, except for the first two lines being garbled.

```
Monit 5.27.0
Service Name
beastie OK
weenas_api Not
sshd OK
smbd OK
ntpd OK
nmbd OK
rootfs OK
homefs OK
```

The NR (record number or row number) variable can help by only printing only rows greater than 2.

`monit -B summary | awk '(NR>2) { print $1, $2 }'`

Also notice that it really only works when everything is in an OK status. It breaks down when things are in a state like "Not monitored" or anything else with two or more words. That's because the indentation for the summary is only a single space. If it were two spaces like the output of `monit status`, we could simply use an awk delimiter of two spaces just like we did in the previous example. To get around this, we need to fall back to cutting up the output with substr() again.

But, this time, substr() gives the status and all the trailing spaces after it. Awk doesn't have a trim() function, but it does have gsub(), which is a global substitution using a regular expression for the search term. Let's say we put the status into a variable with `status=substr($0, 35, 28);` (That's grabbing 28 characters starting at column 35, most of which are probably trailing spaces.)

The next step is to send the status variable to gsub() for trailing space removal, like this: `status=substr($0, 35, 28); gsub(/[ ]+$/, "", status);` Notice that gsub does not return the output, but rather acts directly on the status variable that is passed in the parameter list. This is different than most programming languages, except for maybe C. Do not try to condense it to one step with status=gsub(/[ ]+$/, "",substr($0, 35, 28)); It's not going to work.

Now that we have a solution for cutting trailing space, all that's left is to JSONify it.

`monit -B summary | awk 'BEGIN { printf "{" } (NR>2) { service=substr($0, 2, 32); gsub(/[ ]+$/, "", service); status=substr($0, 35, 28); gsub(/[ ]+$/, "", status); type=substr($0, 63, 18); gsub(/[ ]+$/, "", type); printf "%s  \"service\": \"%s\", \"status\": \"%s\",\"type\": \"%s\"", (++count==1)?"\n":",\n", service, status, type } END { printf "\n}" }'`

It looks like a big ugly beast, but it's not so bad when you consider it's doing the same exact operation on three different variables (`substr();` then `gsub()`.) The `[ ]+$` regex bit in gsub() simply means grab up as many spaces as you can before the end of the line and replace them with nothing. It the `$` end of line anchor that keeps it from removing spaces in between words, too. The rest is just printing the result and getting the commas in the right place.

Running it gives the following summary:

```
{
  "service": "beastie", "status": "OK","type": "System",
  "service": "weenas_api", "status": "Not monitored","type": "Process",
  "service": "sshd", "status": "OK","type": "Process",
  "service": "smbd", "status": "OK","type": "Process",
  "service": "nmbd", "status": "OK","type": "Process",
  "service": "ntpd", "status": "OK","type": "Process",
  "service": "rootfs", "status": "OK","type": "Filesystem",
  "service": "homefs", "status": "OK","type": "Filesystem",
  "service": "fusefs", "status": "OK","type": "Program"
}
```
Notice how even the "Not monitored" status is complete with space between the words, but no spaces trailing. 

To get information about monit itself (which was thrown away in the first line) we can just add a service definition in the /usr/local/etc/monit.d directory. Call it `monit.conf` and put one line in it: `check process monit with match monit`. That's it. Do a `service monit reload` and monit, along with its state will appear in the output. (Of course, if monit wasn't running, we wouldn't get any output at all.)

Perhaps even better, we can make a minor change to the middle printf in the awk program to make the service name a key in a key value pair, where the value is an object containing the status and the type. It's easier to see with an example.

```
{
  "beastie": { "status": "OK","type": "System" },
  "weenas_api": { "status": "Not monitored","type": "Process" },
  "sshd": { "status": "OK","type": "Process" },
  "smbd": { "status": "OK","type": "Process" },
  "nmbd": { "status": "OK","type": "Process" },
  "ntpd": { "status": "OK","type": "Process" },
  "monit": { "status": "OK","type": "Process" },
  "rootfs": { "status": "OK","type": "Filesystem" },
  "homefs": { "status": "OK","type": "Filesystem" },
  "fusefs": { "status": "OK","type": "Program" }
}
```

This is the command that produced the output above:

```
monit -B summary | awk 'BEGIN { printf "{" } (NR>2) { service=substr($0, 2, 32); gsub(/[ ]+$/, "", service); status=substr($0, 35, 28); gsub(/[ ]+$/, "", status); type=substr($0, 63, 18); gsub(/[ ]+$/, "", type); printf "%s  \"%s\": { \"status\": \"%s\",\"type\": \"%s\" }", (++count==1)?"\n":",\n", service, status, type } END { printf "\n}" }'
```

There we have it -- a summary of services in JSON format, ready to be displayed in any manner imaginable. If you want to take it farther and set up email alerts, look into the manual page or the [Monit How-To Docs](https://mmonit.com/wiki/Monit/HowTo).

## Additional Reference

For a web-scraping method using PHP, see the following page: https://petermolnar.net/article/monit-web-status-to-json-with-php/

Each Raspberry Pi has a revision code, a 32-bit integer that gives details on the hardware. This code is exposed using `sysctl -n hw.board.revision` on FreeBSD (or `cat /proc/cpuinfo` on Linux.) Once you have the code in your possession, it's a matter of examining certain bit values to find out information like CPU type, RAM size, and more. This can be done with Windows calculator by switching to binary in programmer mode, or with a programming language.

Here's how I did it in JavaScript:

```
    function getRpiInfo(callback) {
      let url = '/system/board/revcode';
      let board = {};

      // This information con be found on the Raspberry Pi home page. https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/
      let types = ["A", "B", "A+", "B+", "2B", "Alpha", "CM1", "3B", "Zero", "CM3", "Zero W", "3B+", "3A+", "Internal Use", "CM3+", "4B"];
      let processors = ["BCM2835 Single-Core ARM 11", "BCM2836 Quad-Core Cortex-A7", "BCM2837 Quad-Core Cortex-A53", "BCM2711 Quad-Core Cortex-A72"];
      let manufacturers = ["Sony UK", "Egoman", "Embest", "Sony Japan", "Embest", "Stadium"];
      let ram_sizes = ["256MB", "512MB", "1GB", "2GB", "4GB", "8GB"];
      let warranty = ["intact", "void from over-clocking"];

      // Request the board revision code from the API.
      document.body.style.cursor = 'wait';
      let xhttp = new XMLHttpRequest();
      xhttp.onreadystatechange = function () {
        if (this.readyState == 4) {
          if (this.status == 200) {

            // Response should be: <32-bit integer>
            board.revisionCode = JSON.parse(this.responseText);

            // Decode the bits of the revision code.
            board.rev = board.revisionCode & 0x0F;
            board.type = types[board.revisionCode >>> 4 & 0xFF];
            board.processor = processors[board.revisionCode >>> 12 & 0x0F];
            board.manufacturer = manufacturers[board.revisionCode >>> 16 & 0x0F];
            board.ram = ram_sizes[board.revisionCode >>> 20 & 0x07];
            board.warranty = warranty[board.revisionCode & 0x2000];
            callback(board);
          }
          else {
            alert('Error: ' + this.responseText);
          }
          document.body.style.cursor = 'default';
        }
      };
      xhttp.open('GET', url, true);
      xhttp.setRequestHeader('Authorization', authHeader);
      xhttp.send();
    }
```

The script above makes an AJAX-style call to an API that returns the revision code, examines the various components, ad then passes it off to a callback function to be displayed on a web page.

It can be simplified greatly by leaving out the API call parts and concentrating only on the identification pieces.

```
    function getRpiInfo(callback) {
      let board = {};
      board.revisionCode = 10620993;  // This is the code taken from one of my Raspberry Pis. Replace it with your own revision code.

      // This information can be found on the Raspberry Pi home page. https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/
      let types = ["A", "B", "A+", "B+", "2B", "Alpha", "CM1", "3B", "Zero", "CM3", "Zero W", "3B+", "3A+", "Internal Use", "CM3+", "4B"];
      let processors = ["BCM2835 Single-Core ARM 11", "BCM2836 Quad-Core Cortex-A7", "BCM2837 Quad-Core Cortex-A53", "BCM2711 Quad-Core Cortex-A72"];
      let manufacturers = ["Sony UK", "Egoman", "Embest", "Sony Japan", "Embest", "Stadium"];
      let ram_sizes = ["256MB", "512MB", "1GB", "2GB", "4GB", "8GB"];
      let warranty = ["intact", "void from over-clocking"];

      // Decode the bits of the revision code.
      board.rev = board.revisionCode & 0x0F;  // The update to a particular line, e.g. 2B rev. 1.
      board.type = types[board.revisionCode >>> 4 & 0xFF];  // The model number.
      board.processor = processors[board.revisionCode >>> 12 & 0x0F];  // The model of Broadcomm ARM.
      board.manufacturer = manufacturers[board.revisionCode >>> 16 & 0x0F];  // Where the board was made.
      board.ram = ram_sizes[board.revisionCode >>> 20 & 0x07];  // Amount of RAM installed.
      board.warranty = warranty[board.revisionCode & 0x2000];  // 1 = warranty is void.
```

Running this for my Pi, I get: 2B rev. 1, BCM2836 Quad-Core Cortex-A7, 1GB RAM. Manufactured by Embest. Warranty is intact.

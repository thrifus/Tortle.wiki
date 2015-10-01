Using Tortle is just as easy as installing, there's only two arguments!

### Argument 1 - Enabling
Type `tortle -e` or `tortle --enable` to enable Tor and set your SOCKS proxy to 127.0.0.1:9050 (if using the default address and port).

<br>

### Argument 2 - Disabling
Type `tortle -d` or `tortle --disable` to disable Tor and turn off the SOCKS proxy.

<br>

# Notes:
__Notes on SOCKS proxy__
+ Tortle does not require a third party SOCKS proxy service, it sets the SOCKS proxy in System Preferences.


__Notes on Tor setup__
+ Tor looks for a __torcc__ file, which has a default location of __/usr/local/etc/tor/torcc__. If you've never created a torcc file before, there should be a file called __torcc.sample__ to help you get started.
+ Tortle specifies the `--runasdaemon 1` argument when enabling Tor, so you don't need to specify that in your torcc file if you normally do that.
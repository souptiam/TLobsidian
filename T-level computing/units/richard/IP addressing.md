
  128   64   32   16   8   4   2   1
  0        0     1      0   1   0   1   1 = 43

  1          1     1     1   1   1   1   1 = 255

networks are defined through their left most oclet

192.168.32.170

192.168.32 is the network ID

170 Is the host ID

there are network classes

class A the first left is the network ID

255.0.0.0 this allows 16,581,375 computers as its 255^3

class B the 2 left ones are the network ID

255.255.0.0 this allows 65,025 computers as its 255^2

class C only the right one is the host ID

255.255.255.0 this only allows 255 computers

### cisco terminal

enable to go into admin mode

enable secret (password here) sets a password to enter admin mode

config to go into configuration mode

exit to go back a mode

interface (or int) fa0/1 (fa0/1 is the port being used by the switch)

int range fa0/1-4 (changes the range of any ports specified)

shutdown shuts the PC using the port

no shutdown reverses the action



obfuscate - meaning to hide something
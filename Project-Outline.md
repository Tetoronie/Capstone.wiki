![Project Outline Map](https://github.com/Tetoronie/Capstone/blob/master/capstone-mind-map.png)

# Bionic Hand Hacking
## Create safe testing environment
* Keep other bluetooth devices away to prevent them from getting affected, and also keep other devices away to prevent unknown connections to hand

### Bluetooth Research
* Using Kali, snoop for the bluetooth signal from the hand. May require other peripherals to search for and hack hand. Main goal of the project

#### Eavesdropping on connection
* Listen in on usual conversation between the hand and its paired phone
#### Decode/analyze traffic
* Review traffic to see what is being sent to the hand when app switches modes, and analyze this
#### Hijack Bluetooth connection
* Connect to the hand with another device (phone/laptop) that the hand is not paired with.
#### Send commands to hand
* Using what is learned from analyzing the Bluetooth connection traffic, send commands to the hand to change its mode without the users prompt.

### Access Code
* If bionic hand has an access port or can be accessed wirelessly. Likely hard, dangerous for the hand and probably not wanted by the developers.

#### Rewrite to modify functions,modes, grips
* Using what is learned from analyzing the Bluetooth connection traffic, send commands to the hand to change its mode without the users prompt.

### Grip chip
* Small Bluetooth tiles that can change function of hand when in proximity. Could attempt to mimic this without chip. This feature is only available with the I-limb quantum, which is hard to get

#### Hide chips
* Conceal these grip chips in places where a hand would normally go to change its function, seemingly randomly

#### Mimic chips
* Mimic the Bluetooth signal of a grip chip to change the hands mode
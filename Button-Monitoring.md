# API Reference
Useful links: 
* https://wiki.zeroy.com/index.php?title=Call_of_Duty_4:_Scripting_Reference_-_Player
<hr>

### player notifyOnPlayerCommand( \<event\>, \<command\> )
Create an event for when the player sends the specified command
```JS
onPlayerConnect() {
	while(true) {
		level waittill("connected", player);
		player notifyOnPlayerCommand("menu_open", "+actionslot 1"); //N / D-pad Up
		player notifyOnPlayerCommand("menu_up", "+actionslot 1"); //N / D-pad Up - these 2 won't interfere, and can make things easier
		player thread onPlayerSpawned();
	}
}

onPlayerSpawned() {
	self endon("disconnect");

	while(true) {
		self waittill("spawned_player");
		self thread menu_think();
	}
}

menu_think() {
	self endon("disconnect");
	self endon("death");

	while(true) {
		self waittill("menu_open");
		self iPrintLn("Pressed Dpad-Up!");
	}
}
```
<hr>

### player attackButtonPressed()
### player adsButtonPressed()
### player useButtonPressed()
### player meleeButtonPressed()
### player fragButtonPressed()
### player secondaryOffHandButtonPressed()
Returns a boolean that's true if the button is pressed - a rather limiting choice, but can still be occasionally useful
```JS
onPlayerConnect() {
	while(true) {
		level waittill("connected", player);
		player thread onPlayerSpawn();
	}
}

//self is "player", since it was given the context when started up
onPlayerSpawn() {
	self endon("disconnect");

	while(true) {
		self waittill("spawned");
		self thread _think();
	}
}

_think() {
	self endon("disconnect"); //forcefully stop this function if the player disconnects
	self endon("death");

	while(true) {
		if(self attackButtonPressed())           self iPrintLn("[{+attack}]");
		if(self adsButtonPressed())              self iPrintLn("[{+toggleads_throw}] or [{+speed_throw}]");
		if(self useButtonPressed())              self iPrintLn("[{+usereload}] or [{+activate}]");
		if(self meleeButtonPressed())            self iPrintLn("[{+melee}]");
		if(self fragButtonPressed())             self iPrintLn("[{+frag}]");
		if(self secondaryOffHandButtonPressed()) self iPrintLn("[{+smoke}]");

		wait 1/30; //30fps
	}
}
```

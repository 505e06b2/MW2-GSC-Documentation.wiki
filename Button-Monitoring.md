# Reference
Useful links: 
* https://wiki.zeroy.com/index.php?title=Call_of_Duty_4:_Scripting_Reference_-_Player
<hr>

### notifyOnPlayerCommand( \<event\>, \<command\> )
Create an event for when the player sends the specified command
```JS
onPlayerConnect() {
	while(true) {
		level waittill("connected", player);
		player notifyOnPlayerCommand("menu_open", "+actionslot 1"); //N / D-pad Up
		player notifyOnPlayerCommand("menu_up", "+actionslot 1"); //N / D-pad Up - these 2 won't interfere, but can make things easier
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

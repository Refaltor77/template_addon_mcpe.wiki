# Welcome EasyAddon WIKI 🏆

---
### Simple example (scripting) :
```TS
// Loader (main class entry)
import Init from "./framework/Init";
import {EVENTS} from "./framework/events/EventList";
import {onBreak} from "./events/onBreak";

export default class Loader extends Init
{
    public onStart(): void
    {
        // function to register events and cmd
        this.registerEvent(EVENTS.blockBreakEvent, new onBreak());
    }
}
```
#### event break block : 
```TS
import Listener from "../framework/events/Listener";
import BlockBreakEvent from "../framework/events/types/block/BlockBreakEvent";
import Loader from "../Loader";

export class onBreak extends Listener
{
    onEvent(event: BlockBreakEvent, loader: Loader)
    {
        const player = event.getPlayer();
        player.sendMessage("Hello EasyAddon ! EVENT: PlayerBreakBlock");
        event.cancel(true);

        loader.getWorld().broadcastMessage("§aHello EasyAddon !");
        loader.getWorld().broadcastMessage("§aHello EasyAddon !", "§c[easyaddon]");
    }
}
```
FI's inventory system is designed to support both multiplayer and the rider system, allowing you to possess Pawns with your Spirit and use their inventories to build structures server-side.

# Relevant Components

Spirit has:
* my_inventory "virtual" member, which is assigned upon rider mount and dismount. my_inventory will only be set for this spirit if our client is the multiplayer authority over this spirit - in other words, if this is our player spirit. Spirit only knows how to use PawnInventory so far.
* $InventoryHud, which actually contains the reference to my_inventory, displays a Pawn's inventory items, and handles the actions and gestures that edit the inventory. Once InventoryHud is done editing an Inventory, it notifies the Inventory of changes with Inventory.notify_changed(Inventory.ChangedFrom.Local). 
    * HotbarViewer displays the contents of the hotbar and updates ItemSlots when my_inventory broadcasts changes. If you click on the slots or the gutter the slot_clicked or gutter_clicked signals get emitted.
    * StorageViewer displays the contents of the regular inventory and updates ItemSlots when my_inventory broadcasts changes (both LOCAL and REMOTE changes). Ditto on slot_clicked and gutter_clicked signals.
    * CursorSlot, which is a special item slot that follows the cursor. Think of it as your "hand". Mirrors PawnInventory.cursor_slot

Pawn has:
* inventory member, which contains the original PawnInventory.
* InventorySync, a custom class for synchronizing an Inventory across multiplayer. When slots are locally changed, slot data is synchronized to the server and then "everyone else" using a MultiplayerRequest.

# Inventory Change Workflow - Moving inventory items (left click on hotbar)

On the client:
* InventorySlotViewer emits 'clicked' signal
* ==> HotbarViewer._on_slot_clicked
* ==> InventoryHud._on_slot_clicked
* calls InventoryHud_on_slot_left_click
* calls my_inventory.swap_with_cursor_slot, then calls my_inventory.notify_changed(Inventory.ChangedFrom.LOCAL) to seal the deal
* I need to refactor Inventory.notify_changed, I can return early if this function emits all_slots_changed.
* Inventory emits 'slots_changed' signal with LOCAL
* ==> HotbarViewer updates the specific slot locally
* in parallel ==> InventorySync._on_slots_changed responds only to LOCAL changes  [PICKLER GOES HERE]
* calls slots_sync.request on the client
* slots_sync emits approved on the server and "everyone else"

On the server and "everyone else" (all other clients that aren't the originating client)
* ==> InventorySync._on_slots_sync_approved() deserializes the stuff then marks specific slots changed with InventorySlot.mark_changed() [PICKLER GOES HERE]
* calls Inventory.notify_changed(REMOTE)
* Inventory emits 'slots_changed' signal with REMOTE
* ==> HotbarViewer updates the specific slot locally
* sets InventorySlotViewer.item
* the end!

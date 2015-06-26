**Game's functionalities are basically the chess rules, which includes:**
* Game turns system.
* Board custom mapping ("y" & "x" axes Coordinates)
* Basic allowed pieces moves.
* Complex moves detection including: 
    * King won't move to places where it can be eaten.
    * Don't allow moves that leave the king in check.
    * Break allowed movements if there is a piece in the way.
    * Castling king-tower.

=

**Some extra features has been added as well:**
* Hover the squares the piece can move.
* Hover closest square (where is the piece going to move).
* The game uses a bit of Unity's physics, to simulate the drop fall.
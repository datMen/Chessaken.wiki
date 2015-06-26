# Board
Main class, it controls general game stuff.
* **Game related functions:**
    * Change turn when a team moves a piece.
    * Check if a player lost (checkmate).

* **Squares related functions:**
    * Get the closest square from a position in the scene.
    * Hover all squares the piece can move.
    * Check if squares between the king and a castling tower are not targeted by an enemy.

* **Pieces related functions:**
    * Check if the king is in check.
    * Destroy a piece when its eaten.
    * Check if the king is in check.
    * Destroy a piece when its eaten.

# Piece
This class represents a piece in the board.
* **Moves related functions:**
    * Depending of the piece, it will have different allowed moves (for example, a bishop will only be able to move diagonally), there are multiple functions to check the different allowed moves.
    * Once the piece is moved to a valid square, its position is updated.
* **Castling system**

# Square
A standard chessboard has 64 squares in total, 32 white and 32 black. This class is used to update its colors & the piece its holding at the moment.

# Coordinate
Since we need to represent board squares, this class is used to hold the x & y axes and the Transform position of the GameObject, no functions required.

# Move
This class is used to represent a piece move. It saves the x & y position of the movement (starting from the piece position) and the type of move (eat, move, jump, etc)

# MoveType
Each type of piece has different types of moves, this enumerator is used to represent these moves, we can distinguish 5 different types: 
* **StartOnly:** This move will be allowed until the piece is moved for the first time, this type of move is also used in the castling system.
* **Move:** Standard move, when a piece moves to a free square.
* **Eat:** When the piece moves to a square that is holding an enemy piece and this piece can eat enemy pieces.
* **EatMove:** Piece can move to a free square or eat an enemy.
* **EatMoveJump:** This type of move is basically like the EatMove one but it has no restrictions in the direction (this piece can jump pieces that are on the destination square way)

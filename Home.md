Welcome to the Galactics- wiki!

Here is the Boss script design:

So I wanted to just write the intended design of the Galactic Boss so you knew what I was going for in the script.
He basically IS a deck of cards.  When the cards reach 0, the next time a button is pressed / card drawn the boss loses and the player wins.

UX:
DAMAGE BOSS BUTTON - Each time a player wants to record damage they press this button and the card deck / life total decrements by 1.
ATTACK PLAYER BUTTON - Each turn (after a player plays) this button is pressed to see what the boss does.
MINION INDICATOR & TOGGLE (up to 3)- Later in the game they will instantiate if the Boss spawns a minion.

DECK - The deck is just a number now but clearly the next step is to define it as an object.  Its has the following properties:
30 Cards
12x Damage cards - Player must mill a card from their deck
5x Mind Wipe cards - Player must discard a card from their hand
6x Energy Drain cards - Player must discard a power Die.
4x Devolve cards - Player must discard a Power
3x Create Minion cards - Minion instantiated

MINION LOGIC - They are created as a result of a boss card turn.  Once instantiated they fight for the boss BUT the players have a chance to control them later in the game.  So the simple logic  when the boss turns a card they run their attack also, UNLESS player charmed.  If player charmed, they become a potential boss target.  So their state machine is something like this once created:

1. If Boss attacks player then they attempt to wake up.  On a RND d6, on a 1-2 they are useless.  4-6 they choose a target.

2. They randomly choose between player 1 and player 2.

3. They communicate 1 point of Damage - Player must mill a card from their deck.

BUT, they need to have a toggle switch that the players flip if they control the minion.  If players gain control then the Boss state machine changes....

BOSS LOGIC - As you can see in the current script a card turns and the player faces some peril.  He simply flips a card and chooses between player 1 and player 2.  But IF a minion has been controlled by the player, now he has additional targets.  There can be up to 3 minions.  So potentially he could have 5 targets.  If a minion is Targeted by a Damage boss card they are destroyed.  If a minion is targeted by any other card, there is no effect (they are already devolved, lazy, and mindless) ;)


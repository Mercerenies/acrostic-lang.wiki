
# Programming in Acrostic

Acrostic is a stack-based esoteric programming language based on the
concept of crossword puzzles. Your program code occupies a
two-dimensional grid space. The instructions are specific words, which
intersect at specific letters as they might in a simple crossword
puzzle. Instructions can be placed horizontally or vertically.

The current state of your program consists of
 * An instruction pointer, which describes what position and direction
   in the code is executing.
 * A value stack, for storing operands to instructions.
 * A storage stack, which can be used for temporary storage of values
   needed later.
 * A handful of global flags, which affect certain instructions.

Every program begins at a starting word. Valid starting words are
`START`, `BEGIN`, and other forms of these words (e.g., `STARTING`,
`BEGUN`, etc.). Your program must have exactly one starting word. For
example, your program could start at

    B
    E
    G
    I
    N

or

    BEGIN

(Note that if you run either of the above snippets in the Acrostic
interpreter, you'll get an error. Single-word programs are disallowed
by the interpreter, for reasons that will become more clear later.)

The program starts by "executing" the starting word from start to
finish. That is, in the first example above, the instruction pointer
starts at `B`, then "executes" the word `BEGIN` (executing a starting
word is a no-op, but it happens nonetheless), and ends facing downward
on the `N`. Now, let's look at something a bit less trivial.

    B
    E
    G
    I
    NINETY

Here, the program starts at `BEGIN`, executes the word `BEGIN`, and
ends on the `N`. The instruction pointer now looks for a new
instruction to execute. Since there's a valid word at the `N`, it
executes `NINETY` next, which pushes the literal number `90` onto the
value stack. Then the instruction pointer finds itself at `Y` facing
right.

If the instruction pointer doesn't find a word at the current
position, it backtracks through the previous word looking for a new
one. So we could have written the above snippet as

     B
     E
     G
    NINETY
     N

This program would begin execution as follows. First, the starting
word `BEGIN` is executed. Then the instruction pointer is at the
bottom `N` facing down. It has no word at `N`, so it backtracks
through `BEGIN`, looking for a word. First, it checks the `I`, where
it finds the word `NINETY`. The word `NINETY` is executed, pushing
`90` onto the value stack.

(TBA)

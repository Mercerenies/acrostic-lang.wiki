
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

The only datatype in Acrostic is the integer. There are no floating
point numbers, no strings, and no other types.

## The Basics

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

(When running these programs in the interpreter, it can be helpful to
pass `-d 1` as command line arguments. This enables printing of the
stack at program termination, which can be helpful for debugging and
learning purposes.)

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

Now, what if we were to do something like this?

          B
          E
          G
          I
    FIFTEEN

If we run this with `-d 1`, the final stack, as it happens, will be
`-15`, not `15`. This is because every command in Acrostic has two
forms: a forward form and a backward form. Which one executes depends
on the direction of traversal. So, in this case, we execute `BEGIN`
forward, ending up on `N`. Then we see the word `FIFTEEN`, but the
instruction pointer is already at the end of the word, so it executes
*backwards*, ending up at the first `F` facing left. A numeric
literal, when executed backward, pushes its negative onto the stack.
So `FIFTEEN`, when executed forward, would push `15`, but executed
backward it pushes `-15`. Generally, the backward form of a word will
perform some sort of inverse operation to the forward, so for example
`ADDITION` will add two numbers forward, but if executed backward it
will subtract them.

An Acrostic program terminates when it executes the starting word
backward. Let's take another look at that last program.

          B
          E
          G
          I
    FIFTEEN

Here's a breakdown of the execution process.
1. Instruction pointer begins at `B` facing down.
2. `BEGIN` is executed forward. The starting word is a no-op. The
   instruction pointer is now at `N` facing down.
3. `FIFTEEN` is executed backward. Literal `-15` is pushed to the
   value stack. The instruction pointer is now at the leftmost
   `F`facing left.
4. The instruction pointer backtracks all the way across the word
   `FIFTEEN`, and the first word it encounters is `BEGIN`. We execute
   `BEGIN` backward, terminating the program.
5. Final value stack is `-15`.

Notice that `FIFTEEN` was only executed once. We backtracked all the
way across it to get back to `BEGIN` (since there were no other words
closer to the start of `FIFTEEN`).

To be clear, when we encounter a word, the decision of whether to
execute it forward or backward is based on where in the word we've
encountered it. If there are more letters after the instruction
pointer, we execute the word forward and the instruction pointer ends
up at the end of the word. If there are more before, we execute
backward and the instruction pointer ends up at the beginning. In the
case of a tie, we execute forward. So, for instance, in the word
`FIFTEEN`, if the instruction pointer finds the `F`, `I`, `F`, or `T`,
it will execute forward, ending up on the `N` and pushing `15`. If it
finds `E`, `E`, or `N`, it will execute backward, ending up on the
first `F` and pushing `-15`.

Sometimes, there are words which behave like one another backward.
Going back to the `ADDITION` example above, `ADDITION` executed
backward is the same as `SUBTRACTION` executed forward, and vice
versa. We call such word pairs *opposite words*.

Instead of using a starting word, we could've used a finishing word
(the opposite of a starting word). The effect is exactly the same
except that the program starts by executing the finishing word
*backward* and must terminate by executing it *forward*. Finishing
words are `END` and `FINISH`, and other forms of those words. So the
following two programs are equivalent.

          B
          E
          G
          I
    FIFTEEN

          F
          I
    FIFTEEN
          I
          S
          H

There must be exactly one either starting or finishing word in a valid
Acrostic program. If there are multiple, or if there is one of each,
then it is an error.

Note also that terminating programs is nontrivial. For these simple
two-word programs, it seems simple enough. But let's suppose we wanted
to add two numbers. (Here, we use the word `SUBTRACTION` backwards to
add two numbers)

       B
       E
       G
       I
       NINETEEN
           H
           I
           R
    SUBTRACTION
           Y

This program will execute the following words in order: `BEGIN`
forward, `NINETEEN` forward, `THIRTY` forward, `SUBTRACTION` backward,
`THIRTY` backward, `NINETEEN` backward, `BEGIN` backward. The
resulting value stack will be, from top to bottom: `-19`, `-30`, `49`.

If we want to terminate a program without it repeating all of the
words in reverse (which we usually do), we must be very careful to
loop back around to the starting word when we're done. To this end,
several no-op instructions are available, which have no effect and can
be executed forward or backward. These include `NOTHING`, `VOID`,
`NULL`, `WAIT`, and `EMPTY`, and various other forms of these words.
We'll use several of these words to "link" our intended end of the
program back to the starting word.

           B
        N  E
        O  G
        T  I
        H  N
    NOTHINGNESS
        N  I
        G  NINETEEN
        N  G   H
        E      I
        S      R
        SUBTRACTION
               Y

Those are the basic rules of evaluation in Acrostic. Now we'll talk
about some more specific features.

## Numeric Literals

There are several numerical literals available. We've already seen
some examples of these in the above code. In particular, every number
from `ZERO` up to `TWENTY` can be written in word form directly, and
many others can as well. The general rule is that if a number can be
expressed concisely as one word, that word can be used. So, for
instance, `FIFTY` or `HUNDRED` can be used, but `TWENTYTWO` cannot (if
you wish to have `22` in your program, you must push `TWENTY`, then
`TWO`, then add them manually).

## Stack Manipulation

There are a few basic stack manipulation instructions. All stack
manipulation commands affect the value stack; there are separate
instructions for the storage stack. Note that I do not list all
synonyms of a given word here, only a few significant ones.
 * `SWAP` / `FLIP` / `EXCHANGE` swaps the top two stack elements. This
   instruction is its own inverse, so executing it forward or backward
   has the same effect.
 * `DUPLICATE` / `CLONE` / `COPY` takes the top stack element and
   duplicates it on top of the stack again. When executed backward,
   this instruction acts like `POP`.
 * `POP` / `REMOVE` / `DISCARD` pops the top stack element and
   discards it. When executed backward, this instruction acts like
   `DUPLICATE`.

## The Storage Stack

There are no stack manipulation commands that operate exclusively on
the storage stack. The two commands which act on it are
 * `STORE` / `PUT` / `DEPOSIT` pops the top value off the value stack
   and pushes it onto the storage stack. When executed backward, it
   acts like `RETRIEVE`.
 * `RETRIEVE` / `GET` / `WITHDRAW` pops the top value off the storage
   stack and pushes it onto the value stack. When executed backward,
   it acts like `STORE`.

## Arithmetic

Arithmetic is fairly basic in Acrostic. The four basic operations
(addition, subtraction, multiplication, division) are supported.
Addition and subtraction are opposites, and multiplication and
division are opposites. All arithmetic functions operate on the value
stack. All arithmetic functions except `DIVISION` push a single result
onto the stack.
 * `ADDITION` / `SUM` / `COMBINE` adds the top two stack elements.
 * `SUBTRACTION` / `DIFFERENCE` subtracts the top stack value from the next stack value.
 * `MULTIPLICATION` / `TIMES` multiplies the top two stack elements.
 * `DIVISION` / `MODULO` divides, using the top stack value as the
   divisor and the next value as the dividend. Two values are pushed
   onto the stack. First, the result of division (truncated toward
   zero) is pushed, then the remainder is pushed.

## Flags

In addition to the two stacks, the interpreter maintains a few
globally-available flags, which can be used to manipulate the behavior
of certain instructions. Currently, there is only one such flag that
is exposed directly to the user. That is the IO mode flag. The
interpreter begins with its IO set to numerical mode, which means any
input or output statements will operate on numbers. By executing the
`ASCII` word forward (or, equivalently, the `NUMBER` word backward),
we can set the IO mode to ASCII mode, and any subsequent input or
output statements will operate on individual characters, treating the
values pushed or popped of the stack as ASCII codes.

## I/O

There are two basic instructions for performing input/output
operations, and they are appropriately opposites of one another.
 * `PRINT` / `DISPLAY` / `OUTPUT` pops a value off the stack and
   displays it to standard output.
 * `READ` / `SCAN` / `INPUT` gets a value from standard input and
   pushes it onto the value stack.

## Branching

There is one aspect of Acrostic evaluation that has not been discussed
yet, and that is of branching statements. There is one branching
instruction `BRANCH`, also available through several synonyms (`IF`,
`CONDITION`, etc.). The branch instruction, when executed either
forward or backward, has no effect. But it will only execute at all
conditionally. If `BRANCH` is encountered and would be executed
forward, it will only execute if the top of the stack is nonzero. If
`BRANCH` is encountered and would be executed backward, it will only
execute if the top of the stack is zero. Let's take a look at an
example.

     A
     D
     DIVISION
     I
     T
     I
    CONDITION
     N

Let's suppose we just finished executing the `ADDITION` instruction
forward, which added two numbers and placed the instruction pointer at
`N` facing downward. We want to backtrack through the word `ADDITION`
to find the next instruction to execute. We start at `N`, where there
is no word. Then we check the `O`. There is a word, but it's a
branching word. We're at the start of the word `CONDITION`, so it's a
forward branching word. We check the top of the stack (but we don't
pop it, simply peek). If the top of the stack is nonzero, `CONDITION`
is executed, and we continue execution at the end of that word. If the
top of the stack is zero, we continue backtracking through `ADDITION`,
eventually reaching the `DIVISION` instruction. This is the only means
of control flow branching in Acrostic.

## Next Steps

Above is a basic overview of the rules of evaluation in Acrostic.
There are instructions that were either not mentioned above or simply
glossed over, and nearly every word mentioned above has additional
synonyms. A full list of all such words and synonyms can be found at
[[Dictionary]].

# Dictionary

   This is a full list of all of the words available in Latitude, sorted alphabetically. Each word lists its behavior, as well as all synonyms and antonyms for the word.

   There are a few conventions worth noting here.
   * Only a few instructions interact with the storage stack. For this reason, the value stack is often simply referred to as "the stack". Unless otherwise noted, the general assumption is that instructions are acting on the value stack.
   * If an instruction attempts to pop arguments off the stack and the stack is empty, that is an error, and the program will terminate immediately with an appropriate error message.

## ADD

Pops two values, adds them together, and pushes the result.

*Synonyms: [ADD](#add), [ADDED](#added), [ADDING](#adding), [ADDITION](#addition), [ADDITIVE](#additive), [ADDS](#adds), [COMBINE](#combine), [COMBINED](#combined), [COMBINES](#combines), [COMBINING](#combining), [SUM](#sum), [SUMMED](#summed), [SUMMING](#summing), [SUMS](#sums)*

*Antonyms: [DIFFER](#differ), [DIFFERED](#differed), [DIFFERENCE](#difference), [DIFFERING](#differing), [DIFFERS](#differs), [SUBTRACT](#subtract), [SUBTRACTED](#subtracted), [SUBTRACTING](#subtracting), [SUBTRACTION](#subtraction), [SUBTRACTS](#subtracts), [WITHOUT](#without)*

## ADDED

See [ADD](#add)

## ADDING

See [ADD](#add)

## ADDITION

See [ADD](#add)

## ADDITIVE

See [ADD](#add)

## ADDS

See [ADD](#add)

## AGAIN

See [DUPLICATE](#duplicate)

## ASCII

Sets the IO flag to "character" mode. All subsequent input and output operations will operate on characters.

*Synonyms: [ASCII](#ascii), [CHARACTER](#character), [CHARACTERS](#characters), [STRING](#string), [STRINGS](#strings), [TEXT](#text), [TEXTS](#texts), [TEXTUAL](#textual), [TEXTUALLY](#textually)*

*Antonyms: [INTEGER](#integer), [INTEGERS](#integers), [NUMBER](#number), [NUMBERS](#numbers), [NUMERICAL](#numerical), [NUMERICALLY](#numerically)*

## BEGAN

See [START](#start)

## BEGIN

See [START](#start)

## BEGINNING

See [START](#start)

## BEGINS

See [START](#start)

## BEGUN

See [START](#start)

## BRANCH

This instruction is a no-op when executed. However, during backtracking, this word will be ignored if the top value of the stack is zero. If used backwards, this word will be ignored if the top value of the stack is nonzero. If the stack is empty, a branch will never be taken, either forward or backward.

*Synonyms: [BRANCH](#branch), [BRANCHED](#branched), [BRANCHES](#branches), [BRANCHING](#branching), [CONDITION](#condition), [CONDITIONAL](#conditional), [CONDITIONALLY](#conditionally), [CONDITIONALS](#conditionals), [CONDITIONS](#conditions), [IF](#if)*

## BRANCHED

See [BRANCH](#branch)

## BRANCHES

See [BRANCH](#branch)

## BRANCHING

See [BRANCH](#branch)

## BY

See [DIVIDE](#divide)

## CENTURY

See [HUNDRED](#hundred)

## CHARACTER

See [ASCII](#ascii)

## CHARACTERS

See [ASCII](#ascii)

## CLONE

See [DUPLICATE](#duplicate)

## CLONED

See [DUPLICATE](#duplicate)

## CLONES

See [DUPLICATE](#duplicate)

## CLONING

See [DUPLICATE](#duplicate)

## COMBINE

See [ADD](#add)

## COMBINED

See [ADD](#add)

## COMBINES

See [ADD](#add)

## COMBINING

See [ADD](#add)

## CONDITION

See [BRANCH](#branch)

## CONDITIONAL

See [BRANCH](#branch)

## CONDITIONALLY

See [BRANCH](#branch)

## CONDITIONALS

See [BRANCH](#branch)

## CONDITIONS

See [BRANCH](#branch)

## COPIED

See [DUPLICATE](#duplicate)

## COPIES

See [DUPLICATE](#duplicate)

## COPY

See [DUPLICATE](#duplicate)

## COPYING

See [DUPLICATE](#duplicate)

## DECADE

See [TEN](#ten)

## DECADES

See [TEN](#ten)

## DELETE

See [POP](#pop)

## DELETED

See [POP](#pop)

## DELETES

See [POP](#pop)

## DELETING

See [POP](#pop)

## DEPOSIT

See [STORE](#store)

## DEPOSITED

See [STORE](#store)

## DEPOSITING

See [STORE](#store)

## DEPOSITS

See [STORE](#store)

## DIFFER

See [SUBTRACT](#subtract)

## DIFFERED

See [SUBTRACT](#subtract)

## DIFFERENCE

See [SUBTRACT](#subtract)

## DIFFERING

See [SUBTRACT](#subtract)

## DIFFERS

See [SUBTRACT](#subtract)

## DISCARD

See [POP](#pop)

## DISCARDED

See [POP](#pop)

## DISCARDING

See [POP](#pop)

## DISCARDS

See [POP](#pop)

## DISPLAY

See [PRINT](#print)

## DISPLAYED

See [PRINT](#print)

## DISPLAYING

See [PRINT](#print)

## DISPLAYS

See [PRINT](#print)

## DITTO

See [DUPLICATE](#duplicate)

## DIVIDE

Pops two values and divides them. The top value is the divisor and the next value is the dividend. First, the quotient (truncated toward zero) is pushed, then the remainder of division is pushed onto the stack. In the case of division by zero, the program terminates with an error immediately.

*Synonyms: [BY](#by), [DIVIDE](#divide), [DIVIDED](#divided), [DIVIDES](#divides), [DIVIDING](#dividing), [DIVISION](#division), [DIVISIONS](#divisions), [MODULO](#modulo), [QUOTIENT](#quotient), [REMAINDER](#remainder), [REMAINDERS](#remainders)*

*Antonyms: [MULTIPLIED](#multiplied), [MULTIPLIES](#multiplies), [MULTIPLY](#multiply), [MULTIPLYING](#multiplying), [OF](#of), [TIMES](#times)*

## DIVIDED

See [DIVIDE](#divide)

## DIVIDES

See [DIVIDE](#divide)

## DIVIDING

See [DIVIDE](#divide)

## DIVISION

See [DIVIDE](#divide)

## DIVISIONS

See [DIVIDE](#divide)

## DOUBLE

See [TWO](#two)

## DOZEN

See [TWELVE](#twelve)

## DUO

See [TWO](#two)

## DUPLICATE

Pops one value off the stack and pushes it twice, effectively duplicating the value.

*Synonyms: [AGAIN](#again), [CLONE](#clone), [CLONED](#cloned), [CLONES](#clones), [CLONING](#cloning), [COPIED](#copied), [COPIES](#copies), [COPY](#copy), [COPYING](#copying), [DITTO](#ditto), [DUPLICATE](#duplicate), [DUPLICATED](#duplicated), [DUPLICATES](#duplicates), [DUPLICATING](#duplicating)*

*Antonyms: [DELETE](#delete), [DELETED](#deleted), [DELETES](#deletes), [DELETING](#deleting), [DISCARD](#discard), [DISCARDED](#discarded), [DISCARDING](#discarding), [DISCARDS](#discards), [POP](#pop), [POPPED](#popped), [POPPING](#popping), [POPS](#pops), [REMOVE](#remove), [REMOVED](#removed), [REMOVES](#removes), [REMOVING](#removing)*

## DUPLICATED

See [DUPLICATE](#duplicate)

## DUPLICATES

See [DUPLICATE](#duplicate)

## DUPLICATING

See [DUPLICATE](#duplicate)

## EIGHT

Pushes the literal number 8 onto the value stack. If executed backwards, pushes the literal number -8 onto the stack.

*Synonyms: [EIGHT](#eight)*

## EIGHTEEN

Pushes the literal number 18 onto the value stack. If executed backwards, pushes the literal number -18 onto the stack.

*Synonyms: [EIGHTEEN](#eighteen)*

## EIGHTY

Pushes the literal number 80 onto the value stack. If executed backwards, pushes the literal number -80 onto the stack.

*Synonyms: [EIGHTY](#eighty)*

## ELEVEN

Pushes the literal number 11 onto the value stack. If executed backwards, pushes the literal number -11 onto the stack.

*Synonyms: [ELEVEN](#eleven)*

## EMPTINESS

See [NOTHING](#nothing)

## EMPTY

See [NOTHING](#nothing)

## END

Finishing word. This marks the entrypoint of the program (backwards) and, when executed forward, terminates the program.

*Synonyms: [END](#end), [ENDED](#ended), [ENDING](#ending), [ENDS](#ends), [FINISH](#finish), [FINISHED](#finished), [FINISHES](#finishes), [FINISHING](#finishing)*

*Antonyms: [BEGAN](#began), [BEGIN](#begin), [BEGINNING](#beginning), [BEGINS](#begins), [BEGUN](#begun), [START](#start), [STARTED](#started), [STARTING](#starting), [STARTS](#starts)*

## ENDED

See [END](#end)

## ENDING

See [END](#end)

## ENDS

See [END](#end)

## EXCHANGE

See [SWAP](#swap)

## EXCHANGED

See [SWAP](#swap)

## EXCHANGES

See [SWAP](#swap)

## EXCHANGING

See [SWAP](#swap)

## FETCH

See [RETRIEVE](#retrieve)

## FETCHED

See [RETRIEVE](#retrieve)

## FETCHES

See [RETRIEVE](#retrieve)

## FETCHING

See [RETRIEVE](#retrieve)

## FIFTEEN

Pushes the literal number 15 onto the value stack. If executed backwards, pushes the literal number -15 onto the stack.

*Synonyms: [FIFTEEN](#fifteen)*

## FIFTY

Pushes the literal number 50 onto the value stack. If executed backwards, pushes the literal number -50 onto the stack.

*Synonyms: [FIFTY](#fifty)*

## FINISH

See [END](#end)

## FINISHED

See [END](#end)

## FINISHES

See [END](#end)

## FINISHING

See [END](#end)

## FIVE

Pushes the literal number 5 onto the value stack. If executed backwards, pushes the literal number -5 onto the stack.

*Synonyms: [FIVE](#five), [QUINTUPLE](#quintuple)*

## FLIP

See [SWAP](#swap)

## FLIPPED

See [SWAP](#swap)

## FLIPPING

See [SWAP](#swap)

## FLIPS

See [SWAP](#swap)

## FORTNIGHT

See [TWENTY](#twenty)

## FORTY

Pushes the literal number 40 onto the value stack. If executed backwards, pushes the literal number -40 onto the stack.

*Synonyms: [FORTY](#forty)*

## FOUR

Pushes the literal number 4 onto the value stack. If executed backwards, pushes the literal number -4 onto the stack.

*Synonyms: [FOUR](#four), [QUADRUPLE](#quadruple)*

## FOURTEEN

Pushes the literal number 14 onto the value stack. If executed backwards, pushes the literal number -14 onto the stack.

*Synonyms: [FOURTEEN](#fourteen)*

## GET

See [RETRIEVE](#retrieve)

## GETS

See [RETRIEVE](#retrieve)

## GETTING

See [RETRIEVE](#retrieve)

## GOT

See [RETRIEVE](#retrieve)

## HOARD

See [STORE](#store)

## HOARDED

See [STORE](#store)

## HOARDING

See [STORE](#store)

## HOARDS

See [STORE](#store)

## HUNDRED

Pushes the literal number 100 onto the value stack. If executed backwards, pushes the literal number -100 onto the stack.

*Synonyms: [CENTURY](#century), [HUNDRED](#hundred)*

## IF

See [BRANCH](#branch)

## INPUT

See [SCAN](#scan)

## INPUTS

See [SCAN](#scan)

## INPUTTED

See [SCAN](#scan)

## INPUTTING

See [SCAN](#scan)

## INTEGER

See [NUMBER](#number)

## INTEGERS

See [NUMBER](#number)

## KEEP

See [STORE](#store)

## KEEPING

See [STORE](#store)

## KEEPS

See [STORE](#store)

## KEPT

See [STORE](#store)

## MODULO

See [DIVIDE](#divide)

## MULTIPLIED

See [MULTIPLY](#multiply)

## MULTIPLIES

See [MULTIPLY](#multiply)

## MULTIPLY

Pops two values, multiplies them together, and pushes the result.

*Synonyms: [MULTIPLIED](#multiplied), [MULTIPLIES](#multiplies), [MULTIPLY](#multiply), [MULTIPLYING](#multiplying), [OF](#of), [TIMES](#times)*

*Antonyms: [BY](#by), [DIVIDE](#divide), [DIVIDED](#divided), [DIVIDES](#divides), [DIVIDING](#dividing), [DIVISION](#division), [DIVISIONS](#divisions), [MODULO](#modulo), [QUOTIENT](#quotient), [REMAINDER](#remainder), [REMAINDERS](#remainders)*

## MULTIPLYING

See [MULTIPLY](#multiply)

## NIL

See [NOTHING](#nothing)

## NILS

See [NOTHING](#nothing)

## NINE

Pushes the literal number 9 onto the value stack. If executed backwards, pushes the literal number -9 onto the stack.

*Synonyms: [NINE](#nine)*

## NINETEEN

Pushes the literal number 19 onto the value stack. If executed backwards, pushes the literal number -19 onto the stack.

*Synonyms: [NINETEEN](#nineteen)*

## NINETY

Pushes the literal number 90 onto the value stack. If executed backwards, pushes the literal number -90 onto the stack.

*Synonyms: [NINETY](#ninety)*

## NONE

See [ZERO](#zero)

## NOTHING

This instruction has no effect, whether executed forward or backward.

*Synonyms: [EMPTINESS](#emptiness), [EMPTINESS](#emptiness), [EMPTY](#empty), [NIL](#nil), [NILS](#nils), [NOTHING](#nothing), [NOTHINGNESS](#nothingness), [NULL](#null), [NULLS](#nulls), [REST](#rest), [RESTED](#rested), [RESTING](#resting), [RESTS](#rests), [STANDBY](#standby), [VOID](#void), [VOIDED](#voided), [VOIDING](#voiding), [VOIDS](#voids), [WAIT](#wait), [WAITED](#waited), [WAITING](#waiting), [WAITS](#waits)*

*Antonyms: [EMPTINESS](#emptiness), [EMPTINESS](#emptiness), [EMPTY](#empty), [NIL](#nil), [NILS](#nils), [NOTHING](#nothing), [NOTHINGNESS](#nothingness), [NULL](#null), [NULLS](#nulls), [REST](#rest), [RESTED](#rested), [RESTING](#resting), [RESTS](#rests), [STANDBY](#standby), [VOID](#void), [VOIDED](#voided), [VOIDING](#voiding), [VOIDS](#voids), [WAIT](#wait), [WAITED](#waited), [WAITING](#waiting), [WAITS](#waits)*

## NOTHINGNESS

See [NOTHING](#nothing)

## NULL

See [NOTHING](#nothing)

## NULLS

See [NOTHING](#nothing)

## NUMBER

Sets the IO flag to "number" mode. All subsequent input and output operations will operate on integers.

*Synonyms: [INTEGER](#integer), [INTEGERS](#integers), [NUMBER](#number), [NUMBERS](#numbers), [NUMERICAL](#numerical), [NUMERICALLY](#numerically)*

*Antonyms: [ASCII](#ascii), [CHARACTER](#character), [CHARACTERS](#characters), [STRING](#string), [STRINGS](#strings), [TEXT](#text), [TEXTS](#texts), [TEXTUAL](#textual), [TEXTUALLY](#textually)*

## NUMBERS

See [NUMBER](#number)

## NUMERICAL

See [NUMBER](#number)

## NUMERICALLY

See [NUMBER](#number)

## OF

See [MULTIPLY](#multiply)

## ONE

Pushes the literal number 1 onto the value stack. If executed backwards, pushes the literal number -1 onto the stack.

*Synonyms: [ONE](#one), [SINGLE](#single), [SINGULAR](#singular)*

## OUTPUT

See [PRINT](#print)

## OUTPUTS

See [PRINT](#print)

## OUTPUTTED

See [PRINT](#print)

## OUTPUTTING

See [PRINT](#print)

## PAIR

See [TWO](#two)

## POP

Pops one value off the stack and discards it.

*Synonyms: [DELETE](#delete), [DELETED](#deleted), [DELETES](#deletes), [DELETING](#deleting), [DISCARD](#discard), [DISCARDED](#discarded), [DISCARDING](#discarding), [DISCARDS](#discards), [POP](#pop), [POPPED](#popped), [POPPING](#popping), [POPS](#pops), [REMOVE](#remove), [REMOVED](#removed), [REMOVES](#removes), [REMOVING](#removing)*

*Antonyms: [AGAIN](#again), [CLONE](#clone), [CLONED](#cloned), [CLONES](#clones), [CLONING](#cloning), [COPIED](#copied), [COPIES](#copies), [COPY](#copy), [COPYING](#copying), [DITTO](#ditto), [DUPLICATE](#duplicate), [DUPLICATED](#duplicated), [DUPLICATES](#duplicates), [DUPLICATING](#duplicating)*

## POPPED

See [POP](#pop)

## POPPING

See [POP](#pop)

## POPS

See [POP](#pop)

## PRINT

Pops the top of the value stack and prints it. If the IO flag is in character mode, a single character is printed, whose ASCII value is the top value on the stack. If the IO flag is in number mode, the value of the top of the stack is printed numerically in base 10.

*Synonyms: [DISPLAY](#display), [DISPLAYED](#displayed), [DISPLAYING](#displaying), [DISPLAYS](#displays), [OUTPUT](#output), [OUTPUTS](#outputs), [OUTPUTTED](#outputted), [OUTPUTTING](#outputting), [PRINT](#print), [PRINTED](#printed), [PRINTING](#printing), [PRINTS](#prints), [WRITE](#write), [WRITES](#writes), [WRITING](#writing), [WROTE](#wrote)*

*Antonyms: [INPUT](#input), [INPUTS](#inputs), [INPUTTED](#inputted), [INPUTTING](#inputting), [READ](#read), [READING](#reading), [READS](#reads), [SCAN](#scan), [SCANNED](#scanned), [SCANNING](#scanning), [SCANS](#scans)*

## PRINTED

See [PRINT](#print)

## PRINTING

See [PRINT](#print)

## PRINTS

See [PRINT](#print)

## PUT

See [STORE](#store)

## PUTS

See [STORE](#store)

## PUTTING

See [STORE](#store)

## QUADRUPLE

See [FOUR](#four)

## QUARTER

Pushes the literal number 25 onto the value stack. If executed backwards, pushes the literal number -25 onto the stack.

*Synonyms: [QUARTER](#quarter)*

## QUINTUPLE

See [FIVE](#five)

## QUOTIENT

See [DIVIDE](#divide)

## READ

See [SCAN](#scan)

## READING

See [SCAN](#scan)

## READS

See [SCAN](#scan)

## RECALL

See [RETRIEVE](#retrieve)

## RECALLED

See [RETRIEVE](#retrieve)

## RECALLING

See [RETRIEVE](#retrieve)

## RECALLS

See [RETRIEVE](#retrieve)

## RECLAIM

See [RETRIEVE](#retrieve)

## RECLAIMED

See [RETRIEVE](#retrieve)

## RECLAIMING

See [RETRIEVE](#retrieve)

## RECLAIMS

See [RETRIEVE](#retrieve)

## REMAINDER

See [DIVIDE](#divide)

## REMAINDERS

See [DIVIDE](#divide)

## REMOVE

See [POP](#pop)

## REMOVED

See [POP](#pop)

## REMOVES

See [POP](#pop)

## REMOVING

See [POP](#pop)

## REST

See [NOTHING](#nothing)

## RESTED

See [NOTHING](#nothing)

## RESTING

See [NOTHING](#nothing)

## RESTS

See [NOTHING](#nothing)

## RETRIEVE

Pops one value off the storage stack and pushes it onto the value stack.

*Synonyms: [FETCH](#fetch), [FETCHED](#fetched), [FETCHES](#fetches), [FETCHING](#fetching), [GET](#get), [GETS](#gets), [GETTING](#getting), [GOT](#got), [RECALL](#recall), [RECALLED](#recalled), [RECALLING](#recalling), [RECALLS](#recalls), [RECLAIM](#reclaim), [RECLAIMED](#reclaimed), [RECLAIMING](#reclaiming), [RECLAIMS](#reclaims), [RETRIEVE](#retrieve), [RETRIEVED](#retrieved), [RETRIEVES](#retrieves), [RETRIEVING](#retrieving), [WITHDRAW](#withdraw), [WITHDRAWAL](#withdrawal), [WITHDRAWALS](#withdrawals), [WITHDRAWING](#withdrawing), [WITHDRAWS](#withdraws), [WITHDREW](#withdrew)*

*Antonyms: [DEPOSIT](#deposit), [DEPOSITED](#deposited), [DEPOSITING](#depositing), [DEPOSITS](#deposits), [HOARD](#hoard), [HOARDED](#hoarded), [HOARDING](#hoarding), [HOARDS](#hoards), [KEEP](#keep), [KEEPING](#keeping), [KEEPS](#keeps), [KEPT](#kept), [PUT](#put), [PUTS](#puts), [PUTTING](#putting), [STASH](#stash), [STASHED](#stashed), [STASHES](#stashes), [STASHING](#stashing), [STORE](#store), [STORED](#stored), [STORES](#stores), [STORING](#storing)*

## RETRIEVED

See [RETRIEVE](#retrieve)

## RETRIEVES

See [RETRIEVE](#retrieve)

## RETRIEVING

See [RETRIEVE](#retrieve)

## SCAN

Reads input from the user and pushes it to the top of the value stack. If the IO flag is in character mode, a single character is read, and its ASCII value is pushed. If the IO flag is in number mode, a sequence of digits is read and their numerical value (in base 10) is pushed.

*Synonyms: [INPUT](#input), [INPUTS](#inputs), [INPUTTED](#inputted), [INPUTTING](#inputting), [READ](#read), [READING](#reading), [READS](#reads), [SCAN](#scan), [SCANNED](#scanned), [SCANNING](#scanning), [SCANS](#scans)*

*Antonyms: [DISPLAY](#display), [DISPLAYED](#displayed), [DISPLAYING](#displaying), [DISPLAYS](#displays), [OUTPUT](#output), [OUTPUTS](#outputs), [OUTPUTTED](#outputted), [OUTPUTTING](#outputting), [PRINT](#print), [PRINTED](#printed), [PRINTING](#printing), [PRINTS](#prints), [WRITE](#write), [WRITES](#writes), [WRITING](#writing), [WROTE](#wrote)*

## SCANNED

See [SCAN](#scan)

## SCANNING

See [SCAN](#scan)

## SCANS

See [SCAN](#scan)

## SEVEN

Pushes the literal number 7 onto the value stack. If executed backwards, pushes the literal number -7 onto the stack.

*Synonyms: [SEVEN](#seven)*

## SEVENTEEN

Pushes the literal number 17 onto the value stack. If executed backwards, pushes the literal number -17 onto the stack.

*Synonyms: [SEVENTEEN](#seventeen)*

## SEVENTY

Pushes the literal number 70 onto the value stack. If executed backwards, pushes the literal number -70 onto the stack.

*Synonyms: [SEVENTY](#seventy)*

## SINGLE

See [ONE](#one)

## SINGULAR

See [ONE](#one)

## SIX

Pushes the literal number 6 onto the value stack. If executed backwards, pushes the literal number -6 onto the stack.

*Synonyms: [SIX](#six)*

## SIXTEEN

Pushes the literal number 16 onto the value stack. If executed backwards, pushes the literal number -16 onto the stack.

*Synonyms: [SIXTEEN](#sixteen)*

## SIXTY

Pushes the literal number 60 onto the value stack. If executed backwards, pushes the literal number -60 onto the stack.

*Synonyms: [SIXTY](#sixty)*

## STANDBY

See [NOTHING](#nothing)

## START

Starting word. This marks the entrypoint of the program and, when executed backward, terminates the program.

*Synonyms: [BEGAN](#began), [BEGIN](#begin), [BEGINNING](#beginning), [BEGINS](#begins), [BEGUN](#begun), [START](#start), [STARTED](#started), [STARTING](#starting), [STARTS](#starts)*

*Antonyms: [END](#end), [ENDED](#ended), [ENDING](#ending), [ENDS](#ends), [FINISH](#finish), [FINISHED](#finished), [FINISHES](#finishes), [FINISHING](#finishing)*

## STARTED

See [START](#start)

## STARTING

See [START](#start)

## STARTS

See [START](#start)

## STASH

See [STORE](#store)

## STASHED

See [STORE](#store)

## STASHES

See [STORE](#store)

## STASHING

See [STORE](#store)

## STORE

Pops one value off the value stack and pushes it onto the storage stack.

*Synonyms: [DEPOSIT](#deposit), [DEPOSITED](#deposited), [DEPOSITING](#depositing), [DEPOSITS](#deposits), [HOARD](#hoard), [HOARDED](#hoarded), [HOARDING](#hoarding), [HOARDS](#hoards), [KEEP](#keep), [KEEPING](#keeping), [KEEPS](#keeps), [KEPT](#kept), [PUT](#put), [PUTS](#puts), [PUTTING](#putting), [STASH](#stash), [STASHED](#stashed), [STASHES](#stashes), [STASHING](#stashing), [STORE](#store), [STORED](#stored), [STORES](#stores), [STORING](#storing)*

*Antonyms: [FETCH](#fetch), [FETCHED](#fetched), [FETCHES](#fetches), [FETCHING](#fetching), [GET](#get), [GETS](#gets), [GETTING](#getting), [GOT](#got), [RECALL](#recall), [RECALLED](#recalled), [RECALLING](#recalling), [RECALLS](#recalls), [RECLAIM](#reclaim), [RECLAIMED](#reclaimed), [RECLAIMING](#reclaiming), [RECLAIMS](#reclaims), [RETRIEVE](#retrieve), [RETRIEVED](#retrieved), [RETRIEVES](#retrieves), [RETRIEVING](#retrieving), [WITHDRAW](#withdraw), [WITHDRAWAL](#withdrawal), [WITHDRAWALS](#withdrawals), [WITHDRAWING](#withdrawing), [WITHDRAWS](#withdraws), [WITHDREW](#withdrew)*

## STORED

See [STORE](#store)

## STORES

See [STORE](#store)

## STORING

See [STORE](#store)

## STRING

See [ASCII](#ascii)

## STRINGS

See [ASCII](#ascii)

## SUBTRACT

Pops two values, subtracts the first value popped from the second, and pushes the result.

*Synonyms: [DIFFER](#differ), [DIFFERED](#differed), [DIFFERENCE](#difference), [DIFFERING](#differing), [DIFFERS](#differs), [SUBTRACT](#subtract), [SUBTRACTED](#subtracted), [SUBTRACTING](#subtracting), [SUBTRACTION](#subtraction), [SUBTRACTS](#subtracts), [WITHOUT](#without)*

*Antonyms: [ADD](#add), [ADDED](#added), [ADDING](#adding), [ADDITION](#addition), [ADDITIVE](#additive), [ADDS](#adds), [COMBINE](#combine), [COMBINED](#combined), [COMBINES](#combines), [COMBINING](#combining), [SUM](#sum), [SUMMED](#summed), [SUMMING](#summing), [SUMS](#sums)*

## SUBTRACTED

See [SUBTRACT](#subtract)

## SUBTRACTING

See [SUBTRACT](#subtract)

## SUBTRACTION

See [SUBTRACT](#subtract)

## SUBTRACTS

See [SUBTRACT](#subtract)

## SUM

See [ADD](#add)

## SUMMED

See [ADD](#add)

## SUMMING

See [ADD](#add)

## SUMS

See [ADD](#add)

## SWAP

Swaps the top two values on the value stack.

*Synonyms: [EXCHANGE](#exchange), [EXCHANGED](#exchanged), [EXCHANGES](#exchanges), [EXCHANGING](#exchanging), [FLIP](#flip), [FLIPPED](#flipped), [FLIPPING](#flipping), [FLIPS](#flips), [SWAP](#swap), [SWAPPED](#swapped), [SWAPPING](#swapping), [SWAPS](#swaps), [SWITCH](#switch), [SWITCHED](#switched), [SWITCHES](#switches), [SWITCHING](#switching)*

*Antonyms: [EXCHANGE](#exchange), [EXCHANGED](#exchanged), [EXCHANGES](#exchanges), [EXCHANGING](#exchanging), [FLIP](#flip), [FLIPPED](#flipped), [FLIPPING](#flipping), [FLIPS](#flips), [SWAP](#swap), [SWAPPED](#swapped), [SWAPPING](#swapping), [SWAPS](#swaps), [SWITCH](#switch), [SWITCHED](#switched), [SWITCHES](#switches), [SWITCHING](#switching)*

## SWAPPED

See [SWAP](#swap)

## SWAPPING

See [SWAP](#swap)

## SWAPS

See [SWAP](#swap)

## SWITCH

See [SWAP](#swap)

## SWITCHED

See [SWAP](#swap)

## SWITCHES

See [SWAP](#swap)

## SWITCHING

See [SWAP](#swap)

## TEN

Pushes the literal number 10 onto the value stack. If executed backwards, pushes the literal number -10 onto the stack.

*Synonyms: [DECADE](#decade), [DECADES](#decades), [TEN](#ten)*

## TEXT

See [ASCII](#ascii)

## TEXTS

See [ASCII](#ascii)

## TEXTUAL

See [ASCII](#ascii)

## TEXTUALLY

See [ASCII](#ascii)

## THIRTEEN

Pushes the literal number 13 onto the value stack. If executed backwards, pushes the literal number -13 onto the stack.

*Synonyms: [THIRTEEN](#thirteen)*

## THIRTY

Pushes the literal number 30 onto the value stack. If executed backwards, pushes the literal number -30 onto the stack.

*Synonyms: [THIRTY](#thirty)*

## THREE

Pushes the literal number 3 onto the value stack. If executed backwards, pushes the literal number -3 onto the stack.

*Synonyms: [THREE](#three), [TRIO](#trio), [TRIPLE](#triple)*

## TIMES

See [MULTIPLY](#multiply)

## TRIO

See [THREE](#three)

## TRIPLE

See [THREE](#three)

## TWELVE

Pushes the literal number 12 onto the value stack. If executed backwards, pushes the literal number -12 onto the stack.

*Synonyms: [DOZEN](#dozen), [TWELVE](#twelve)*

## TWENTY

Pushes the literal number 20 onto the value stack. If executed backwards, pushes the literal number -20 onto the stack.

*Synonyms: [FORTNIGHT](#fortnight), [TWENTY](#twenty)*

## TWO

Pushes the literal number 2 onto the value stack. If executed backwards, pushes the literal number -2 onto the stack.

*Synonyms: [DOUBLE](#double), [DUO](#duo), [PAIR](#pair), [TWO](#two)*

## VOID

See [NOTHING](#nothing)

## VOIDED

See [NOTHING](#nothing)

## VOIDING

See [NOTHING](#nothing)

## VOIDS

See [NOTHING](#nothing)

## WAIT

See [NOTHING](#nothing)

## WAITED

See [NOTHING](#nothing)

## WAITING

See [NOTHING](#nothing)

## WAITS

See [NOTHING](#nothing)

## WITHDRAW

See [RETRIEVE](#retrieve)

## WITHDRAWAL

See [RETRIEVE](#retrieve)

## WITHDRAWALS

See [RETRIEVE](#retrieve)

## WITHDRAWING

See [RETRIEVE](#retrieve)

## WITHDRAWS

See [RETRIEVE](#retrieve)

## WITHDREW

See [RETRIEVE](#retrieve)

## WITHOUT

See [SUBTRACT](#subtract)

## WRITE

See [PRINT](#print)

## WRITES

See [PRINT](#print)

## WRITING

See [PRINT](#print)

## WROTE

See [PRINT](#print)

## ZERO

Pushes the literal number 0 onto the value stack. If executed backwards, pushes the literal number 0 onto the stack.

*Synonyms: [NONE](#none), [ZERO](#zero), [ZILCH](#zilch)*

## ZILCH

See [ZERO](#zero)

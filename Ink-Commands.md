The following commands are available while writing the Ink script. Any questions or feedback should be sent to the programmers, preferably Vitor.

## Speak
The most basic command, it is used to make a character say something. The syntax is `[Character's name]: [Sentence]`. For example:

`Cassandra: Itz Morbin Time!`

This will make Cassandra say the corresponding line. Anything after the `:` will be said by the character, and can include any character (special or not)

**Important:** This command is not considered a special command, and thus does not require the `>>` at the start. Also, each line should be tagged with a unique ID to be used during translation.


## MoveTo
Moves one object towards another object. The syntax is `>> MoveTo [Target] [Destination]`. For example:

`>> MoveTo Cassandra McDonalds`

This will make Cassandra move towards McDonalds
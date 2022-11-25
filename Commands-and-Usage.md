# Commands

### Commands can be invoked by using `/` commands or directly mentioning Baiken.

- **Command**: `/frames`. \
Displays the frame data of a move along with an image.\
Example: `/frames baiken 236K`.
  
- **Command**: `/hitboxes`. \
Displays the hitbox images of a character's move. \
Example: `/hitboxes goldlewis 426H`.
  
- **Command**: `/moves`.\
Displays all the moves and inputs of a character.\
Example: `/moves sol`.

- **Command**: `/aliases`.\
Displays all the aliases for each normal/special/super move of a character.\
Example: `/aliases leo`.

- **Command**: `/nicknames`.\
Displays all the nicknames for each character.

- **Command**: `/update`.\
**This command only works for owners.** \
Meaning that it requires an instance of the source code to use it. \
Updates the frame data according to [**dustloop**](https://dustloop.com).

- **Command**: `/register`.\
**This command only works for owners.** \
Registers all slash commands in the current server or in every server the bot is in.

- **Command**: `/request`.\
Sends a request or feedback to the dev.

- **Command**: `/help`.\
Displays a help message.

# Usage notes.

 - ### **`/`** commands can be substituted with direct mentions if preferred.
   - Doing so will enable the use of shorthand commands.
      - Example: `@Baiken f sol 2k` same as `/frames sol 2k`.
      - Example: `@Baiken h ky 6p` same as `/hitboxes ky 6p`.
      - Example: `@Baiken m leo` same as `/moves leo`.
      - Example: `@Baiken a chipp` same as `/aliases chipp`.


- **All searching is case insensitive.**
  - All names, nicknames, moves and aliases are case agnostic.
  - Example: `/hitboxes ky dp` = `/hitboxes KY dP`.

- **Character searching specifics.**
  - Character can be found either using a part of their name, or any of the [nicknames](https://github.com/yakiimoninja/baiken/blob/main/data/nicknames.json) that exist.
  - Example: `/frames Happy Chaos cs` = `/frames happy cs` = `/frames hc cs`.

- **Move searching specifics.**
  - Moves can be found either using a part of their name, their input, or any of the aliases that exist.
  - Example: `/frames Anji Needles` = `/frames Anji 236H P` = `/frames Anji ichi`.

- **When searching for a charged move  the `[]` can be omitted.**
  - Example: `/frames May [4]6S`.
  - Example: `/frames may 46S`.

- **For a fully charged dust attack the alias `5D!` can be used instead.**
  - Example: `/frames chipp 5D!`.

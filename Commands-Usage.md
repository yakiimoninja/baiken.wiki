# Usage
 - **`/` commands can be substituted with direct mentions if preferred.**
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

# Character specifics
- **For normals that have levels like Nagoriyuki.**
  - Add the level number next to the normal.
  - For Level 1 `fS`: `/frames nago fs`. 
  - For Level 2 `fS`: `/frames nago fs2`.
  - For Level 3 `fS`: `/frames nago fs3`.
  - If it's a level 1 normal nothing needs to be added since it's the default state.

- **For specials that have levels like Goldlewis.**
  - Add the level number next to the special.
  - For Level 1 `Thunderbird`: `/frames gold Drone`.
  - For Level 2 `Thunderbird`: `/frames gold Drone 2`.
  - For Level 3 `Thunderbird`: `/frames gold Drone 3`.
  - The above is not always the case depending on the special move and alias used.
  - For Level 1 `Thunderbird`: `/frames gold D1`.
  - For Level 2 `Thunderbird`: `/frames gold D2`.
  - For Level 3 `Thunderbird`: `/frames gold D3`.
  - See `/aliases gold` for more info on his aliases.

- **For Testament's different Grave Reaper versions use as shown.**
  - Regular version: `/frames testament 236S`.
  - Partially charged version: `/frames testament 236S!`.
  - Fully charged version: `/frames testament 236S!!`.

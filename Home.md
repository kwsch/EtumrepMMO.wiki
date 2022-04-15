# Before Starting  
This program is intended for non-CFW users to reverse Pokémon seeds for RNG manipulation. Currently, this program handles Pokémon from:
- Mass Outbreaks (MO) and Massive Mass Outbreaks (MMO).
- Regular single-spawn encounters (e.g. guaranteed alphas that respawn after sleeping).
- Regular varied-spawn encounters (e.g. non-outbreak spawners that can generate multiple Pokémon at once).

### Requirements  
- The use of another CFW console to obtain Pokémon data through trade.
- [.NET Runtime 6.0.3](https://dotnet.microsoft.com/en-us/download/dotnet/6.0) for your specific OS.
- [Microsoft Visual C++ Redistributable](https://docs.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-170) for your specific OS.

# Mass Outbreaks and Massive Mass Outbreaks  
### Getting the Group Seed  
- Find a Mass Outbreak or Massive Mass Outbreak of interest. 
- Save your game before touching anything in the outbreak. Do not save the game anymore after this.
- Count the number of Pokémon in the first wave and second wave (if applicable) of your outbreak. If this is an MMO, note the species generated in the second bonus wave.
- Catch the first 4 Pokémon that were already present; alternatively, if you caught them in the previous step, make sure you know which ones they are.
- Go back to Jubilife Village and enter trade with the CFW console to get the .pa8 files for the 4 Pokémon.
- Reset your game.
- Create a folder named `mons` where the console app executable is. Place all 4 pa8 files in the `mons` folder. You shouldn't have any other files in there.
- Run EtumrepMMO.ConsoleApp.exe. Take note of your group seed.  

_EtumrepMMO can solve the group seed with 2-3 of the first 4 Pokémon, but this will fail if the first Pokémon generated is not one of the 2-3. Since it's very difficult to tell which one is the first Pokémon, checking all 4 is recommended._

### Getting the Path
- Refer to the [PermuteMMO wiki](https://github.com/kwsch/PermuteMMO/wiki) for generating a `spawner.json`. Open this in a text editor.
- Fill in the group seed you got from the previous step.
- Fill in the species number (National Dex).
- For MMOs, find the encounter table hashes in [Encounters_NHO.txt](https://gist.github.com/Lusamine/eaf012b35bfde9c15905c811d5d8fb5a) and fill it in for the BaseTable and BonusTable.
    - Leave BonusTable as 0 if you don't have a bonus table.
    - Leave both BaseTable and BonusTable as 0 if you are doing a regular MO.
- Run PermuteMMO.ConsoleApp.exe to visualize paths.

### Following the Path
- Refer to the [PermuteMMO wiki](https://github.com/kwsch/PermuteMMO/wiki#interpreting-output) for how to interpret the output.

# Regular Spawners  
### Getting the Seed  
- Find the spawner of interest. 
- Create a folder named `mons` where the console app executable is.
- If it is a multi-spawner, catch everything present and put them in the `mons` folder.
- If it is a single-spawner, catch the Pokémon present and use sleep cycles at camp to generate further Pokémon. Catch at least one additional Pokémon. Put all of these in the `mons` folder.
- Run EtumrepMMO.ConsoleApp.exe. Take note of your group seed.  

### Getting the Path
- You will need to use your calculator app of choice to predict further spawns with the group seed. This is not handled within this program.
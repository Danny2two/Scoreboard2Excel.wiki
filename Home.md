# Welcome to the Scoreboard2Excel wiki!

![Playtime (2)](https://user-images.githubusercontent.com/46586676/170032353-2728456e-cbdc-4e19-a4b4-226dd044873b.png)

To use this you will need [Python-NBT](https://github.com/TowardtheStars/Python-NBT), [pandas](https://github.com/pandas-dev/pandas/) and [openpyxl](https://openpyxl.readthedocs.io/en/stable/) as well as Python 3.8 or higher (may work with lower but not tested)

This is my first somewhat useful python script, but I know it could use lots of improvement. 

This is a fairly simple way to get data from your Minecraft scoreboards into Excel.
1. Copy the "scoreboard.dat" file from your Minecraft world data folder
2. Put the copy of the scoreboard.dat into the same folder as this python script 
3. Execute this script, either from an IDE or from a terminal passing in scoreboard objectives.

If all went according to plan you now have the scoreboards you want in excel. 

Exporting to excel makes columns of Names and Scores, making it very easy to graph or manipulate. 

If you need scoreboards to export I recommend the stats datapacks from [Vanilla Tweaks](https://vanillatweaks.net/picker/datapacks/).
It tracks lots of interesting things.



### For example, executing the script like this from an IDE would search for the terms "ts_Walk","ts_Jump","ts_Sprint" and export them to excel.

> exportscore(search_terms=("ts_Walk","ts_Jump","ts_Sprint"), path_to_scoreboard_dat="scoreboard.dat", exportfilename = "test.xlsx")

![Screenshot 2022-05-24 075309](https://user-images.githubusercontent.com/46586676/170039353-c55f0dd1-287a-491a-ab2f-b71f1848c575.png)


### For CMD use simply call the script and enter in the desired information. 
> python NBTPull.py

![Screenshot 2022-05-24 074854](https://user-images.githubusercontent.com/46586676/170038982-76fd8365-ae9c-474e-8816-ba4e3fe27658.png)

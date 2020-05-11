# Issue "Update Data for Total Cases, Deaths, and Recovered" Completed
Edwin Kim has resolved this issue, re-adding bubbles for the total cases, deaths, and recoveries from April 24, 2020. As such, edits were made to the python files convert_confirmed.py, convert_deaths.py, and convert_recover.py, as well as index.html (for the new bubbles). Furthermore, leaf.txt, leaf2.txt, and leaf3.txt has the updated bubbles. Finally, 04-24-2020.csv was added in place of 03-22-2020.csv, which was deleted from the repository as it is not needed.

Process:
1. Create new file from Johns Hopkins data 04-24-2020.csv
2. Change files convert_confirmed.py, convert_deaths,py, and convert_recover.py to use the new csv
3. Remove all commas from csv to prevent the program from breaking
4. Change the templist number for each category to match the new csv (e.g. province is templist[2])
5. Open terminal and run each python file to get the .txt files
6. Copy + paste these new bubbles into index.html

# Issue "Adjust Size of Bubbles" Opened
This issue was created because the size of the bubbles need to be adjusted. Some of the bubbles for the total cases are way too large for anyone to interpret, making them useless. As such, the size of certain types of bubbles will need to be adjusted so that people can fully see and understand the interactive map.

# Issue "Adjust Size of Bubbles" Completed
Edwin Kim has resolved this issue (where the bubbles were far too large for anyone to use the map), reducing the size of each type of bubble by a certain amount. As such, edits were made to the python files convert_confirmed.py, convert_deaths.py, and convert_recover.py, as well as index.html (for the new bubbles). Furthermore, leaf.txt, leaf2.txt, and leaf3.txt was also updated. The next step is to create a way to "isolate" these bubbles (see just one type). Alexander Chow has been assigned that issue. 

Process:
1. Edit each convert python program to multiply the value of the radius of the bubble by a different amount (e.g. confirmedradius = int(confirmed) * 3 while recoverradius = int(recovered) * 10
2. Run all the programs in terminal to get the new circles
3. Copy + paste these new bubbles into index.html

# Screenshot
This screenshot showcases all the work that has been completed today.

![Screen Shot 2020-05-01 at 8 42 57 PM](https://user-images.githubusercontent.com/55103098/80850887-661de780-8bec-11ea-9c91-7583fb37ecc2.png)
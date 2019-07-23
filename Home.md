You are likely here to get custom item models to work. not to worry, i will show you how. 
First navigate to the diamond_hoe.json in the models folder and open it. 
It should look like this
![](https://imgur.com/a/jP1Tq2C)
Then press control and f and go to replace
Put in the first box diamond_hoe
Put in the second the tool you want and hit replace all.
![](https://imgur.com/a/RNw63Kz)
Make sure it says at the bottom in blue 3 were replaced and then save it as the tool.json you replaced the lines with (like diamond_sword.json)
put it back in the texture pack as the new tool.json. Then go to your item.yml file and under item, put a line that says
material: DIAMOND_SWORD
(or whatever other tool you used)
then follow the texture wiki and youre done!
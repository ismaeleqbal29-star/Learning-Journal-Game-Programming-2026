# My Learning Journal
## 27/10/2026
First entry, today we looked at a dialogue system, first Paul was demonstrating how to code it and was asking us how we could code this as we went along, then he got us to with him however we ran out of time so we are supposed to figure it out on our own.

While working on it in class, i ran into a small issue of the component not reading the script but i solved it by deleting the component and then re-adding it.

## 9/11/2026
Today I tried to the `Dialogue System` we started with Paul last session, however, whilst following the video Paul sent, I had a strange error pop up complaining about the `IEnumerator`, the error specifically was saying that `The type or namespace name 'IEnumerator' could not be found (are you missing a using directive or an assembly reference?)` I don't know exactly what that means and it is getting quite late so I am going to ask Paul about it tomorrow and see if it can be fixed, everthing else was working, it was just when trying to implement a typing out feel to the text otherwise everything else was working.

## 10/11/2026
Today Paul helped me fix the error by just adding at the top of my script, `using System.Collections` which fixed the error, I thought I tried that yesterday but clearly not

## 15/11/2026
Today I began to work on my components for this module, the first one I decided to tackle was the persistent timer/day night cycle which i wanted to call a function every x amount of time which would then trigger other component. The route I decided to go for this component was to use the `InvokeRepeating` function which would allow me to repeat a function with a set amount of time in between, I scripted it and added a `Debug.Log` message so I could see whether or not it was working and thankfully it was.
However, I wanted to be able to change the variables of the time between triggering the function inside of unity so I tried to make a public float which i could then change, but some reason it wasn't liking that and was asking for context, for now i have turned those lines of code off by using `//` in front of the lines but i will try to figure that out.
Another thing i have realised is that I want to call two different functions and i want them to alternate between the two, so i suspect this component will be a bit more complicated however, this is my progress so far.

### Problems Today
Just to list down todays "problems", I am not able to change the time variables for the `InvokeRepeating` inside of unity, and I want to be able to call two functions and alternate between the two.

## 17/11/2026
Paul helped me solve the issue of not being able to change the variables within Unity, turns out I tried every way to do it but the correct way which was `public float timerStart;` when i did it, I added an extra name which wasn't needed, so now I am able to change the variables within Unity which is good.

Then I asked Paul about whether or not I would need to alternate between functions for the day/night cycle and he suggested using a toggle so that instead of using two different functions, it works by toggling the function true then false and alternates, hopefully that will work as I need it to but I won't find out till later I suppose.

I was also having issues with GitHub where it wasn't registering the changes I had made in the previous days, but I just copied over the assets folder from Unity to GitHub as Paul suggested and I think it has fixed itself, don't really know, not very good at using GitHub.

## 18/11/2026
Today I added some `Documentation` to my Unity file which explains what my script does, didn't have too much trouble writing that, I did have an issue with GitHub not recognising my changes again so I tried the fix I did yesterday which did work but it also accidentally got rid of my `Assets` folder in Unity so I copied it from GitHub in Finder, I really need to properly figure out how to use GitHub but other than that, I didn't have any issues today. The documentation has been fully added, I used the documentation I wrote last year for reference but thankfully this script isn't very complicated, I think I am done with this component all being well, I can't think of anything that needs adding or changing with it so I think I am ready to move onto the next component which will either be the sprite swapper or the breakable blocks, I'm not very sure yet, I might do the breakable blocks as it will probably be simpler than the sprite swapper. One other thing I need to figure out for this module is how to calculate my total hours I'm working a day for my `Work Log`, that and remembering to do it

## 22/11/2026
Today I did some research on how to make my breakable blocks component, I want the blocks to break when the player either hits them by jumping, attacking or landing on them but only during the "night" according to the timer i made previously, Paul mentioned that there is a way I could do this without making them rely on each other using a toggle, so I decided to figure out the actual breaking part first, I watched a bunch of tutorials and checked out a bunch of documentations and forum discussions but then I found this tutorial which make Mario style breakable blocks that break from the bottom so I used his method of breaking the blocks without the extra parts of only breaking from below and only the player breaking them because for now I just wanted that when a collider hits them they break, [Mario Style Breakable Blocks](https://www.youtube.com/watch?v=0WReDQ8ZSIA).

I managed to get the breakable blocks working, I added some "blocks" into the scene with some balls that fall from above them and the blocks break on impact which is good, it means the breaking works, it took me some time to get the breaking working, the script works by using Unity Events and I was first triggering the wrong function which was annoying for a while and then I figured it out.

I then tried to figure out how to make the toggling toggle-able, however I couldn't figure out how to do that, I tried using an `if` statement, but I don't think I fully understand how to use 'if' statements enough to get it to work. I then tried using AI to help me figure it out and it was giving some helpful solutions but I don't think it was what I was looking for, so I asked it to show what resources it had gotten it's answers from to see if I could try to understand it and be able to use that knowledge to figure it out, unfortunately that didn't really work out, I suspect it will be something with either an `if` statement or a `bool`, unfortunately I do not at this moment in time know, so that is an issue I need to work on for this component
- [x] blocks breaking on impact working
- [ ] need to figure out how to make them break only when specific conditions are met.

## 24/11/2026
Today I sat down with Paul and he helped me make the blocks break only when the game thinks it is night, we did that by using Unity Events, similar to how I made the blocks break in the first place, we went back to the timer component and made it so that when each time of day is triggered, it activates a Unity Event, which I need to add in the documentation for that. Inside of the `BreakableBlocks` script I added a `bool` which dictates whether or not it is day and if day equals false, meaning night, the blocks will break.

Now this script technically will work but it needs a timer to tell it whether or not it is day, for that, we created a test script that will drop two balls, one during the day so it won't break the blocks and one that drops at night so that the ball will break and in that test script, we had a `Coroutine` that waited for a set amount of time and then set the game to day and releases a ball, and then once the first ball has been released, it waits another set amount of time before setting the game to night and releases the second ball which breaks the block.

To change between the two states of time, we added two Unity Events, one for day and one for night in the test script and then hooked everything together inside the `Inspector`, to do this I created an empty object called `TestBlocks` and attached the script to that and in the `Event System` there was two events, `onNight` and `onDay` and then hooked the blocks up to the events and in `onNight` I didn't tick the box to making it day and in the `onDay` event, ticked the box making it night.

Whilst adding the Unity Events, it came up with an error and because this had happened to me before, I knew what was wrong, it was because I didn't put `using UnityEngine.Events` at the top which is something I check often when an error comes up, is the correct `using` at the top of the script, such as what happened today.

This means that my checklist from last time is completed but I need to add another thing:
- [x] blocks breaking on impact working
- [x] need to figure out how to make them break only when specific conditions are met.
- [ ] need to add Documentation explaining the script and need to update the documentation for the timer and make sure everything is organised accordingly.

## 25/11/2026
Today I didn't really do a lot from a coding point of view, I just began the documentation for the `Breakable Blocks` Component, and i also updated the documentation for the `DayNightTimer` Component which was good, I do now believe that it is completely done thankfully, I do wish i did more work today but didn't really get a lot done unfortunetely.

## 26/11/2026 (kinda)
It is currently half past midnight and I decided that before I go to bed, I will finish off the documentation because I didn't have a lot left to do, just a couple of lines left and then I just wanted to reorganise my folders inside of my Unity Projects because Paul said it would be better if all the needed folders were inside of one folder named the component as it would be easier to export, I think. So I did that all relatively quickly and now I should be done, with those two components, apart from the videos I have to record of them. The only annoying thing that I would like to figure out if possible is why GitHub seems to hate me, every-time I work on components and add changes, they don't register in GitHub Desktop and I don't know why, I have tried soo many different ways to get it to work and it doesn't seem to help, the best thing I can do for now is every time I work on it, I have to go and manually paste my assets folder from Unity into GitHub so it replaces the old one and only then does it register in GitHub, slightly annoying but the best I got right now. At least I can now update my checklist for this component.
- [x] blocks breaking on impact working
- [x] need to figure out how to make them break only when specific conditions are met.
- [x] need to add Documentation explaining the script and need to update the documentation for the timer and make sure everything is organised accordingly.

## 06/12/2026 - pt.1
Today I began work on my `Sprite-Attribute Swapper` and I haven't done much with it but I wanted to write down before I forgot that while trying to create a new Unity project connected to GitHub, it wouldn't connect. It then asked me to change from osxkeychain to git credential manager, which i'm not sure why, but then when I did that, it asked for my GitHub token again which I put in and then finally it worked. But it was very strange so I wanted to note it down before I forget, who knows, this might fix my problems with GitHub Desktop, hopefully.

## 06/12/2026 - pt.2
After helping out with something at home, I went back to work, trying to figure out how to make the sprite swapper work, I knew that it had something to do with `UnityEvents` specifically `UnityStringEvents` however, I could not figure out how to make it work, I have done something with it but I don't really know what I am doing, I tried to do something similar with the other scripts using Unity Events but I can't figure it out, I am going to take a break on it for a bit and when I come back i'll either keep working on it or move on to my last component. I was originally going to make a camera component but I have decided to pivot and make a player movement script because it will work out better for when I combine all of the components together, it makes sense to have a player that can move because I can then demonstrate the breakable blocks, the sprite swapper changing the attributes and the timer tying it all together. Just makes more sense for what I have to do.

## 06/12/2026 - pt.3
Started working on the player movement, and decided to follow what Paul did, to remember how to make the player move and I did all the code to make it move, but for some reason, the player will jump but it won't move side to side, I tried changing the input system to see if that would work, no. I tried rebinding the keys to see if that would work, no. I don't really know why the moving won't work but the jumping will, but I have decided to leave it for now and speak to Paul on Tuesday, for now I am leaving as it is.

## 08/12/2026 - pt.1
it is currently about 2-3 in the morning but i wanted to try and figure out the player movement again because if I could get that working without Paul's help then I could focus and asking him about the player swapper, this time i followed his other video on the player and animator script, did't put any of the animation part in as I was only focused on the movement. I managed to get the jump and moving working this time, I still don't know what went wrong the first time and then I was trying to fix the jumping so I don't keep jumping infinitely to the moon but that broke the jumping so small thing to ask Paul tomorrow, or should I say later today. But very happy about getting some sort of movement fixed, but definitely need to ask Paul for help on the sprite swapper, hopefully I can be done with Game Programming sometime this week so I can focus on OMA. 

## 08/12/2026 - pt.2
Turns out the thing that was broken that stopped the jump from jumping was because I wrote `OnCollider2D` as opposed to `OnCollision2D`. That was the only thing that was broken, so it now works, I just have to do documentation and then finally do the sprite swapper and then put it all together and I will be done, do need to remember to record the components as well.

## 08/12/2026 - pt.3
I have finished the sprite/attribute swapper with some help from Paul, the script uses `Unity Events` and the `Sprite Renderer` to change the sprites and then also change the speed and jump height. It turns out I was over complicating the process to make this work but I actually got quite far with changing the sprite by myself, I was kinda able to figure out how to make slots for more sprites, I was just having trouble with referencing the `Sprite Renderer` but then Paul showed I was over complicating it. Doing this component has helped me to understand how `Unity Events` work better.

Paul also showed me how to fix my `GitHub` issue, turns out I was not opening the project from GitHub but from Unity which is why GitHub wasn't updating, very glad that has been fixed, also helped me remember how to add formulas to `Google Sheets` so I could calculate the amount of time I spent on stuff in my work log.

I am also most probably going to restructure my `Documentation` for all of my components

## 08/12/2026 - pt.4
Without intending to, I have made an extra component, before I left uni, I was helping Zak with one of his components, a character swapper that swaps at the press of a button and each character has different attributes, we were thinking that we would be able to use an `Array` in order to do this however it wasn't going so well because everyone who had done something like this were using the old input system which was causing us issues, we tried to resolve it but couldn't.

Then on the way home, I was thinking about it and looked up some resources on how to convert functions like `get key down` from the old system to the new system, found a very good video that explains it well [GetKeyDown in New Input System (Beginner Unity 6 Tutorial)](https://www.youtube.com/watch?v=wXvwgdvvS9I) and then when I got home I had an idea on how to fix the component, I was going to use the correct button input way I just saw with the code we were, trying , I got the button working but I couldn't remember where we found that script, while looking for it I found another which also looked like it would work and I tried it and worked first or second try, very happy with that [Link to Forum where code came from](https://discussions.unity.com/t/swap-model-prefab-on-button-click/705161). I prepared it as a component and added a quick doc to explain to Zak and then I exported it and sent it to him as a package, hopefully it helps him out, but it has shown me alternative ways to use the input system and reminded me about the usefulness of arrays.

## 10/12/2026
Another update from an unholy hour of morning but I quickly coded a follow camera using Paul's video, just because it will be useful to me in the long run and I want to include it in the prototype game for submission. Thankfully didn't have any issues come up, it worked as expected. I also finished the documentation for the day night timer at some point between last entry and this one, not entirely sure when but that one is done.

## 11-12/12/2026
Mainly did documentation today, finished for the breakable blocks and now also for the player movement. I have also been writing a more in depth look at the code describing what each bit does, it helps me get a better understanding of the code and hopefully will help anyone else who reads it. I am also kinda toying with making another simple component even though I have made four I need plus the character swapper I made to help Zak and the camera follow script, I still kinda want to do more, I am really enjoying coding and this would help with the prototype, I might do it but right now I need to go to bed, as it is 3am right now

## 12/12/2026
Worked on Documentation for sprite swapper, due to how I did two of the components, I am having to write two documentations for each one, one of the docs is an in depth guide to the code and exactly what I did and the other is more of a set of instructions type of doc like how Paul showed us which is fine, I enjoy writing documentation as it helps me understand the code better, and I feel it shows a deeper understanding of the code that I am writing.

## 12-13/12/2026
I have finally finished all of the documentation for all four of the main components, now the final thing to do would be to add them all into the prototype game, however before I do that, I think I will add basic documentation to the extra components I made as well as make one more component as it is a very simple one, I want to make a Death Respawn component, which won't be too hard as I have found a good tutorial which is very simple.

## 13/12/2026
Decided to add a simple documentation to the character swapper component I made to help Zak, and to also further my knowledge, I don't know if I am going to submit it but I want it to be ready for if I do, I think that is going to be it for tonight, I am tired and I need to be getting some rest, but tomorrow what i am most likely going to do is add documentation for the Camera follow script, probably quickly put together the death respawn component and then put everything together, ready for next week.

## 13/12/2026
Completed the documentation for the camera follow component and then quickly put together a death respawn component by following this tutorial [Checkpoints and Respawning](https://www.youtube.com/watch?v=W7UGintd7ek), and I also started on the documentation for it as well, should be done with that today, then the last few things I need to do is put everything together, and record videos of everything working and prep everything for submission.

## 14/12/2026 - pt 1
I have completed the documentation for the death respawn component, now all that is left to do is make the prototype game and record the videos and prep, as mentioned before. I am really enjoying this module, it was hard at first, but as I have gotten further into it, I am enjoying myself more and more to the point where I have to stop myself from doing too many components and focus on my final module, 3D modeling.

## 14/12/2026 - pt 2
Tried to put everything into a project which was the easy part but for some strange reason, everything is breaking as I try to hook everything up, the breakable blocks aren't working, the attribute isn't swapping back, and I have no idea why, at first I thought I was being stupid, which a little bit I was because I found an issue when I was hooking things together but that wasn't the issue and didn't fix much, so now I am very much stuck, will have to ask Paul on Tuesday for some help, or figure it out on my own. Anyway time for bed.

## 15/12/2026
So I came into Uni and asked Paul for some help with debugging the prototype to figure out the problems, first I tackled the blocks, first we added a `Debug.Log` to check if the function was changing back and forth from true and false, turns out, it was only setting the blocks time to false so they thought it was always night. Turns out, the way to fix that was to check a box in the Unity Events in the timer, so in the Event, `OnNight()` I have to leave the box unchecked as I want `setDay` to be false and then in the Event `OnDay()` I need to check the box because I want `setDay` to be true. That then fixed the blocks making them break during the right time of day, I then wanted to see if do it as a tile map as opposed to lots of individual blocks, unfortunately, when you use a tile map, it turns all of the objects into one game object which then means that if you hit any of the blocks, it breaks all of them at once. So I had to keep them as individual blocks, thankfully I had made the blocks as a prefab so I just had to drag as many as I needed into the scene, the only problem with having all of the blocks as their own object is that I had to add each individual object to the Unity Events in Timer, and I had about 11 blocks in the scene, so there might be a better way of doing this if you have lots of blocks, however I don't know what that might be, neither does Paul, all that matters is that it now works.

I then looked at how to fix the attribute swapper, again we used a `Debug.Log` to see if the function was calling correctly and found that it was setting the attributes of the character to be the wolf all the time, it turns out I used the wrong function in the Unity Event, I was supposed to use the dynamic floats as opposed to floats that allow me to add a value.

Now that I have finished debugging that, all I have left to do is record the components and demo, and prep for submission, also I want to update my documentation with images and fix the `[Note]` thing I have in the documentation.

Just finished updating all my documentations so that the `Notes` work turns out I needed `!` and a `>` in order for it to work and I added images to all of my docs as well.

## 16/12/2026
Just Finished recording demo videos for all of my components, and I have put the packages into a google drive, now I just need to make my repositories public and put all of the links into a document for sending

Just finished putting all of the links into a document, now I just need to submit.

This will be my last entry in this journal for this module and I just want to say that I have thoroughly enjoyed myself in this module, sure there were difficult and frustrating times but I enjoyed coding the components, and I plan to work on these components and others over the Christmas to help me with my final year project next year. The only thing that has been quite annoying for me this module especially in the beginning was trying to use GitHub but even then, I have now learned to use it at a basic scale, enough to help me save my changes through the GitHub Desktop. Overall this has been a great learning experience for me, I have learned more markdown, more coding in general and how to better document my process and journey.

To whoever reads this, I hope you have a `Merry Christmas` and a `Happy New Year`

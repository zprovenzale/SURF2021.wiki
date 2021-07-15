## 5/24/21 Introduction

**Reminders on what this lab journal is for**
* Tracking my thought process
* Valuing messy unpolished ideas
* Remembering what I have done
* Communicating to future students
* Communicating to Jordan + teammates
* Communicating to my future self

**Notes from reading all the abstracts/skimming some of the papers on the research projects**\
The bias paper is SO COOL. Dense academic writing is hard for me but the material is fascinating. The whole thing is about computers helping people figure out the assumptions their brain makes that may or may not be serving them. In visual analytics the graphics I was drawn toward making were often Bayesian which makes that more interesting, but it feels less compelling than examining bias. I think data literacy is sooo interesting, I am super invested in accessibility and frustrated with the elitism of information and feel excited about looking at accessibility with data and visualizations, for whom the whole point is to be readable. The personality-traits-affect-visualizations is neat, but the frequency of contradictions stresses me out. Right now I’m leaning toward adaptive filtering and visualizations literacy.

Reading about personality traits and data I notice a strong urge guess which trait I have or find a quiz to tell me. If I know which traits I have, I will pay more attention to them and try to conclude that they are "better." I do not want a personal connection with some traits to skew how I look at the data overall, so I will intentionally avoid categorizing my own personality traits.

Note that when comparing how different people view graphs, the idea is NOT to show that some people/traits are better. The idea is people are different and if we show this person this graph and that person that graph, it will be more useful than if we gave this person that graph and that person this graph. The issue with accessibility is that academic people make all "that" graph, graphs that white wealthy educated people understand easily. We should also make "this" graph, graphs that marginalized people understand well easily.

## 5/25/21 Looking into Visualization Literacy and getting a base idea of the other projects

**Visualization Literacy big idea and tasks:**\
People have varying ability to understand visualizations. If we can classify the literacy needed to understand different visualizations and the literacy of users, we can match people to visuals they can understand. This is an emerging project with room for new terms, definitions, and experiment design.

**Key terms:**
* Visualization literacy - how easily someone can understand various visualizations
* Data poor - have little understanding of/access to data and information

**Initial thoughts on Visualization Literacy Project:**\
This project feels very similar to reading comprehension tests that are rampant in elementary and middle schools. The goal should be making information available to everyone by making visuals that non-academics can understand. The language of "literacy" and "testing" makes me nervous that the project is going to go in a direction of separating people based on their ability to understand graphs and valuing those with "higher literacy" as better or smarter. \
I feel suspicious of the ranking-literacy-score situation. I'm not sure that comprehension of graphs is linear. And I don't think the point is making graphs from people who don't know much about graphs, its about making visualizations for a variety of different people. This work feels exactly the same as the individual differences work except with things like race and education instead of locus of control. I am curious about how linear understanding graphs is-I don't think we can make an assumption either way. Do people with a higher literacy score consistently get more information faster from all the graphs at a lower literacy? Or is it more squiggly, like people with a high school education get more info faster from some graphs and people with at least one degree are better with different graphs? Also, why make higher literacy visualizations? If comprehension is linear why not make all graphs at a lower literacy so they are easier to understand? I don't think I can fully get behind this project without it being mostly critique or proposing a different system, which would maybe be a different project anyway. I love the work of the data is personal paper, that paper is what I thought this project would be, and what I want it to be. Maybe I could write a page or two on the visualizations literacy to give future people who work on it some stuff to think about.

All the collaborators gave lil presentations on the stuff they do, and one was like "if you wanna figure out how to make an algorithm by reading a paper" which is so definitely what I wanna do but I don't remember which project it was. Mel maybe suggested it? Or Jennifer? I wish I knew more about what the work of each project will look like, what my actual time will be spent doing. I think I would like consulting on many of these and I feel curious about all of them and have many questions, but picking one or two to focus on feels hard. I think all the smaller meetings on each project will be very helpful, those are supposed to happen in the next couple days. Jordan's pitch for individual differences was very compelling, especially like convincing cs/ds people to consider all the complexity of people and not only their easily measurable statistical features. I'm super interested in the Data is Personal paper, which is in the Bayesian reasoning project (though I don't really get why its there?) I really like the Bayesian reasoning stuff. It feels like making visualizations easier to understand instead of grouching about how they should be easier to understand, which I am prone to.

Adaptive filtering still seems very cool, and I think it might be the algorithm one. If so that is what I want to work on.

As of today I think I reasonably understand the projects for individual differences, visualizations literacy, and adaptive filtering. I have not read all their papers cover to cover, but I have looked over them enough to get the gist. I have a vague grasp of Bayesian reasoning and large-scale multimodel data. I am most interested in adaptive filtering, and then individual difference and Bayesian reasoning.

## 5/26/2021 Starting Adaptive Filtering, wrapping up looking at other projects

**Adaptive Filtering Work**\
I read the Adaptive Filtering Emily Wall paper more thoroughly, and tried to think about what I would need to implement her algorithm. The main things I would need to learn are Markov chains and some amount of statistics, I think pretty basic distribution and p value stuff which I have learned before but don't remember. I put statistics as don't-like-bad-at on my chart, but this task is motivating enough that I wouldn't mind learning some statistics to do it, and I very much want to be able to create algorithms, and create them based on their explanation in academic papers. Apparently some basic statistics and Markov chains will allow me to build more different algorithms which makes it worth it, and learning whatever skills I need to create an algorithm I read about is a skill I want. I wonder what language this should be in, R is probable and will be hard for me but I am willing to learn it. I feel pretty delighted to join this project.

**Individual Differences Work**\
The individual differences, looking for relevancy seems like it could be terribly tedious, or it could feed the meticulous detail-oriented part of my brain. I feel interested in at least trying it out, maybe working on this project a couple hours a week.

I am getting more interested in Bayesian reasoning. I still don't get what the actual work I would be doing is, but I think the information in all three papers is fascinating and useful. I'm excited for the "more info" meeting tomorrow.

I think I have a decent grasp of all the projects except large-scale multimodel data. Its only article has a paywall and while the premise seems cool I'm not that invested in learning more about it.

I definitely see how all of these projects are related, which feels cool and exciting. I can see many pieces that could be useful for the other projects. 

# Starting Adaptive Filtering Algorithm
Expected Data Structures: \
Data Pt (one per each entry in the data set)\
Interaction (One per interaction type, ie click, hover)\
State (Combination of one data point and one interaction, and maybe probabilities to other states)\
Markov Chain (Keeps track of states)

We need our expected Markov chain, the user inputted chain, and to quantify the coverage and distribution bias based on the difference between them.

**Coverage bias:**\
Expected unique data points after k interactions with N total points can be found by (N^k - (N-k)^k)/(N^(k-1)) as shown in Walls paper. The bias value between 0 and 1 can be found with 1-(numberOfPoints/expectedNumberOfPoints).

Next I need to figure out how to calculate distribution bias, which looks much more difficult.

**Definitions:**\
Markov chain - [Special finite state machine](https://brilliant.org/wiki/markov-chains/#:~:text=A%20Markov%20chain%20is%20a,possible%20future%20states%20are%20fixed.)\
Coverage - how much of the data the user looks at\
Distribution - how evenly the user looks at the data\
Cardinality - size of a set\

## 5/27/2021

Today I went to more presentations of projects. Turns out the algorithm above has already been implemented so that was a waste of time. I'm feeling more hesitant to start working on stuff without guidance and commitment, but it might be a minute before teams are settled and idk what I will do in the meantime.

I'm feeling super excited about Ab's data is personal project, I have lots of ideas about what touches people and why their experiment did not give the results expected. Its hard to make things objectively personal. Making it about Covid was a great try but didn't quite work. I think I could design one that would work. Depending on what we mean by "personal."

## 6/4/2021

I was assigned to visual literacy and Bayes. We have not done a ton this week cause Ab is busy with their dissertation. 

**Initial Addie Visual Literacy Meeting**\
Addie and I met to talk about visual literacy which was super interesting. She is frustrated by how bad education around graphs is, and improving the education system is why she is interested in this project. I'm sure how I feel about that. I think the whole system of education is suspicious and I don't know how much I care about adding to it? At least not in the linear-know-more-or-less-one-type-of-knowledge-elitist way it exists now. I think I would be frustrated with any linear visual literacy system, I think its messier than that and forcing it to be linear reinforces an immoral education system based on valuing "more" educated people over others. I'm trying to think about what types of education I feel comfortable with and how it overlaps with accessibility. Addie and I are working on setting up a meeting with the other ppl on the team to get an idea of their thoughts but we're running out of time.

**Starting Mels Bayes**\
Within Bayes I joined Mels code refactoring project. Its confusing, I'm not totally sure what we are supposed to do. I thiink we are condensing the many files that control the interactive pieces of graphs into one file and make which interactions being used a parameter. Addie, Jeriko, Esa and I are interested in the project. Jeriko and I have experience with javascript and Addie and Esa don't. For the first while at least a lot of collaboration would be good to help Addie and Esa get a foothold in javascript.

## 6/7/2021
 
**Starting Visual Literacy**\
Visual Literacy ppl met with Ab today. People seem pretty excited about the education aspect, and also the non-linear idea. We are all gonna find a piece from previous work that we think is good and that we can build on to discuss in a meeting early next week.

## 6/8/2021

**Setting up Code Refactoring**\
Code refactoring! The students on the project met today to discuss and come up with a game plan. One project: Condense all the Stims into 1 file with a parameter for which to run. For right now, figure out how the code works, add comments, come up with a structure for the one file. Other project: look through Mels code and figure out whats happening. Make it cleaner, more commented, more sensical variable names, etc. For now we will collectively look at Mels code and I might work on the stims part a bit on my own.

**Starting Condensing Stims: Renaming Based on Organization and Interaction**\
I installed visual studio and connected it with github, which was surprisingly hard. Then I added all the stims to html files. I spent a long time looking through the code to figure out which ones were organized by grouped, aligned and randomized, and which had interactions of tooltip, hover, drag, checkbox all (cbAll) and checkbox none (cbNone). Note that the checkboxes all or none refers to whether the boxes begin all checked or none checked. Side thought - what is stims short for?? Anyway after reading the code for a while and coming up with some good guesses about which was which I got stuck and looked for more resources. I found the index file, which labels all the stims!! Which makes sense. I renamed all the files based on their organization and interaction. But, the index file labels organization by "better," "middle," and "worse." I think that better is grouped, middle is aligned, and worse is randomized, but I may have misinterpreted that.

## 6/9/2021

### GitHub HowTo!
**Github on Big Projects HowTo**\
I'm learning how to use github for professional work! Some notes about how it works for a year from now when I get a job: Forking copies a project to your github and makes a branch. Cloning copies a project to your computer. When adding to someone else's project start with forking it, then cloning. Commit frequently and give a message with each commit that says clearly what you changed. You can push in bigger chunks, and create a pull request every now and then. Pushing moves your changes to your forked repository. Pull requests shows your changes to the main persons repository list of your commits, and you can add comments around those commits. Then they can approve or reject each individual commit, and see which ones create conflicts. I would like to think of committing as telling a story, explaining what changes you have made. Say enough that the reader can follow what you have changed and decide whether to keep it, but not so much that they have to search for the relevant info.

### Condensing Stims

**Difference between cbAll and cbNone**\
The only difference between the cbAll and cbNone for each of the three organization types is that in lines 14, 16, 18, and 20 one has "onclick = "checks()"" and the other has "checked onclick = "checks()"" under the div form-id="checks" input-type="checkboxes". Combining these would be the simplest starting place because the differences are so small. But I'm not really sure how to do it. I figure there will be some kind of global variable parameter specifying organization and interaction. Given an organization type and checkbox interaction, if the cb is none then the attribute onclick for the inputs under the form id="checks" would be "checks()", and if the cb is all then the attribute clicked onclick would be "checks()." Unfortunately I only have a loose grasp of tags and attributes. I don't understand the difference between onclick and clicked onclick, but the former must all the checkboxes start unclicked and the latter makes them start clicked.  I also feel a bit lost on the separation between html and javascript, and if thats related to div vs. script. Like can I use an if statement in a div? Can I call a div within a script? How should I make this attribute difference conditional?

**Conditional Attributes of Tags**\
Update I consulted stack overflow, and it looks like I can make a conditional within the line of div, like:\
 <input type="checkbox" id="name" {% if interaction.cbAll %}checked{% endif %}> from this [link]([https://stackoverflow.com/questions/28644951/how-to-apply-conditional-attribute-to-html-element-in-template/28645034#28645034?newreg=099787483a8a49b0a9f22e8a0142e327](https://stackoverflow.com/questions/28644951/how-to-apply-conditional-attribute-to-html-element-in-template/28645034#28645034?newreg=099787483a8a49b0a9f22e8a0142e327))\
Also, I thiiink the checked attribute is independent from the onclick attribute, it just is true or not so it does not need to be set equal to anything.
 
**TODO**\
Next I need to decide how I will represent the organization and interaction variables, like as strings that can be equal to "drag" or "hover," which is probably the most clear to a reader. And put that variable somewhere, eventually as a parameter, which I don't currently know how to do. I also need a way to test code, which will be real tricky. I started downloading the suggested software, but like, I don't know how the stims tie into the rest of the code. What is being used now instead of them? and I don't want to push a change to replace it yet cause my version is noooot working well enough to be reliable. But I editing the code a bunch without testing is scary, so I I'm not sure what to do about that. And then I need to figure out the differences between the other fourteen stims and decide how to combine them (ok and again WHAT does stim stand for. Is saying stims plural appropriate??).

## 6/10/2021

**Condensing Stims: Start with Layout or with Interaction**\
The 15 stims each have one of 3 layouts (organizations): grouped, aligned or randomized. And one of five interactions: tooltip, hover, drag, cbAll, cbNone. I need to start by condensing one of these two categories. Deciding which feels hard. Its not just a matter of which to do first, but which will be a sub-category of the other. I think. I don't have a good enough grasp of how the 15 stims are different to know which method is better or how they would be different and I don't thiiink figuring it out is worth the time I think I should just pick one. dkjfna;kgjaeo'irjg. I guess I will start with layout. I would rather compare three stims in five sections and than compare five modified stims once, because comparing three files is much easier than comparing five. I already did some cbAll vs cbNone stuff but I can go back to that later, it was a good starting place to get me thinking about how to do this but I don't need to keep building from that code comparison now.

w3schools is my best friend learning html. I am heavily referencing it to figure out elements and tags.

**Condensing Stims: Methods for code editing**\
I started actually editing the code to make it conditional. I started with the tooltip interaction, making the layout conditional. I have set aside actual parameters for now because I don't know how to do that. For these three files the first changes are within the script, so I made a global variable "layout" at the very beginning of the script as a placeholder for parameters. I am using the built in compare files feature in vs code (which is soooo useful omg). I am comparing three files, but can only look at two at once with this feature. I am using the grouped layout as a base, comparing each of the other to layouts to the grouped file. The comparing feature lets me go through the files and see any differences, highlighted on the scrollbar. I start by standardizing spacing so the only highlighted pieces require conditionalizing. I then go to each chunk of difference sequentially. So far I have only encountered simple things like different values for variables. I create "if else if" statements and put the correct values in for each layout. I am keeping the order consistent: grouped, aligned, randomized. I chose this order because it matches the order in other descriptions, like in Abs paper, and goes from most extra information for the user to least. (I think that grouped is more helpful than aligned, but it is possible I am wrong which would cause some inconsistencies). I make the same conditional changes to all three documents so they are no longer highlighted as differences between the files. I commit after each new "if else if" statement with a brief description of what I made conditional.

**Switching code refactoring tasks**\
Update we just met with Mel and already did the stims condensing/paramaterizing. Grrrrrrrr. She was worried she'd confused us and didn't realize I was working on it. Soooooo moving on to the next thing! New repository for the second pilot. The new project is adding different scenarios, like disease X, pregnancy, etc. There's 9 scenarios that each have different text and slightly different visualizations that need to be added by the code refactoring team before we can finish this study. 

## 6/11/2021

**Abs Bayes first meeting**
Ahhhhh starting Ab's Bayes!! I'm so excited abt it! I've had burning ideas for next steps for a while and I finally was able to share them and Ab seems lit about it and Esa had another cool idea to build off it and I am so delighted.

## 6/14/2021

**Start trying to get redis**\
Mels Bayes met today and she showed us how to add new scenarios. But we need to install redis to test it and my redis download is super not working. Mel tried to help for a while but it just keeps opening this internet explorer window, and then you can choose open but it opens the same window. Being able to test is critical for this part soooo next thing I need to do is get redis up. Mel said she's just googling which I can do but that if I really get stuck she will help me.

## 6/15/2021

**trying to redis on windows**
Downloading redis on windows is super not working. I tried this links instructions: [https://riptutorial.com/redis/example/29962/installing-and-running-redis-server-on-windows](https://riptutorial.com/redis/example/29962/installing-and-running-redis-server-on-windows) and I got to the end and it was like "you can now use redis" but none of the commands from github/mel are working. I met with Yutong and she's trying this other set of instructions and the whole thing is frustrating and should be working but isn't.

## 6/17/2021

**Still failing to get redis to work, making progress on code-refactoring anyway**\
I have spent a million hours trying to get redis to work with help from Yutong, Ivy, and Mel, and its still not working. Mel showed me a workaround where I run python directly on my computer which lets me do front end stuff, like the scenarios we were trying to fix this week. I added two scenarios with no trouble, thankfully. It was a relief to be able to do something useful after so long failing to get redis to work. But I can't edit back end stuff (although I'm not exactly sure why or what that means) so I still need to get redis working. Its really not and it really should be.

**Github success**\
In other news Mel is sending people having trouble with github to me, because the changes I made with the stims were done the way she wants! Accomplishment! Pride! I like feeling good at things and github is so confusing until its not. And I like showing people how to do stuff and organizing the information in my head in a way that other people can follow. I don't quite want to be a teacher, but I feel excited about training new people in whatever work I end up doing.

## 6/18/2021

**Fiddling**\
Today I helped someone figure out github and brainstormed for the covid-bayes project.

## 6/25/2021
This week I mostly have been brainstorming for covid-bayes. Esa and I are working together in a political direction. I am feeling frustrated with how I can come up with ideas that I am interested in but figuring out what other people or lots of people are interested in is really hard. We started by making a big list of possible political topics, then went through and narrowed them down based on how widely interesting we think they are, how feasible the data is to get, and how well the situation lends itself to a Bayesian reasoning problem. We have sevenish solid ideas, and are gonna meet with Ab and talk to other people about there thoughts on what we have so far before picking final ones.

## 6/30/2021
**Redis workaround**\
Still no redis. The python workaround command is: py -m http.server

**Yay I know things**\
I helped another person with git today! Something was up with their code and I accurately guessed how to fix it from talking to them and looking at their forked git from my end. Heeheehee I like feeling good at coding work. I'm gonna be a freakin master at git by the end of these ten weeks.

**adding comments to what code controls the size of different pieces of the viz in the bayes experiment**\
Working on making the bayes experiment responsive to window size. I super don't know how to do this and I don't know the code I'm working with, so its going slow. I have good guesses about what affects size/position of stuff on the screen, so I am changing certain numbers and seeing what happens and then adding comments to remind my self what changes what. Once I have a better handle on how to change the sizing of different things on the page I'll start making changes to the code other than comments.

## 7/1/2021

**figuring out how to making window size dyamic**\
I've added a bunch of comments to the code (the file static_grouped.html) and finally found a piece that we will definitely want to change to make the screen size dynamic! each scenario has a variable height2 which affects how close the "I am ready to see the next question button" is to the image. Each scenario has its own height2 so I will probably make a function that automatically decreases height2 based on the window size to add in to the already existing height2 values. Also online 143 there is a variable icon_scale which controls the size of the people. The var margin on line 144 controls how close the image is to the words above it. Then there is the margin for the four labels above the image around line 14. 

## 7/2/2021

**Minimum instead of dynamic window size**\
Mel decided instead of making the window size dynamic we would just make a minimum screen size. If their screen size is too small at the beginning they can't take the study and if they make the window size smaller in the middle of the study we prevent them from continuing until they make the screen size bigger. *Frustration from once again doing work that was later decided unecessary.* This is much easier and I implemented it with an event listener for screen size and an alert pop up.

## 7/7/2021

**Getting a code base for Ab's covid bayes project and finalizing politics scenarios**\
For Ab's Covid Bayes (no longer covid lol) we are starting from Mel's code since she made the fun cool parameterized scenarios instead of a bunch of htmls. BUT theres a bunch of stuff we need undo that Mel added for her project that we don't need. We have a running to do list in slack of stuff we need to change. Ab also sent us their version of the code, which is all in google docs??? I don't even know how that works. But Addie copied it all to a github so we can compare them more easily (thank the lords). Next steps are figure out what all we need to change, change it, and add our scenarios. Ab didn't have access to Mels code, so I made the base repository which I guess everyone will fork from and then I will be the pull-request acceptor??? I won't be able to double check that no ones changes anything critical cause I only know what like 15% of the code does, hopefully that goes ok lol.

**Narrowing down politics scenarios**\
We've been working on this for a while even though I haven't written updates, Esa and I came up with a bunch of possible scenarios and a handful of sources and talked them over with the rest of the group to pick the most feasible ones. I didn't realize how much of a barrier finding good studies and numbers would be. The scenarios I ended up with are not as compelling as I want, but finding better ones would be haaaard, just finding these took a long ass time (am I allowed to cuss in a lab journal? I'm gonna decide yes). I found solid studies and calculated the numbers for 4 scenarios. We only need 3, so we yeeted the one about gun/not-gun murder/suicide because Ab said we might have more trouble getting that through the IRB because its an upsetting topic to ask people to think about.

## 7/8/2021

**phrasing politics scenarios**\

**taking fruit out of the survey for Ab is hard**\
I'm working on taking the fruit code out of the bayes study, but its hard. There is a lot of it and its pretty integrated and not commented. I just tried commenting out one chunk, and not only did the code break but it made my computer panic and had to restart, which made this project scarier.

**I GOT FRUIT OUT OF THE STUDY FOR AB**\
AHHHHHH I did it!!!!!! I found the thing!!!!! I commented out two lines of code and now there is no fruit in the study. EEK. The first line was basically "draw the fruit task" in static_grouped.html and the second line was the "go to the fruit directions page" in index.html. There is a looooot of unused code in the static_grouped and also unused files which we could try taking out to make it cleaner and not have the computer doing stuff we don't need it to but it might not be worth the learning curve, and we already don't have any FRUIT. Yay.



## 7/12/2021

**Adding question for Mel**\
For Mel I added a "did the image change" question and yes/no buttons that remember whether the user was right or wrong. Which was harder than it sounds buttons in html are not what I am used to. And we randomly decided whether a square would change and which square.

**To do list for Ab**\
* Make sure there’s a file for each page and add them to the index
* Try to figure out drag and drop
* Change the consent and instructions page text
* Add “are u surprised* question to the graph page
* Add scenario text
* Make all 3 scenario pages show up, in a random order

## 7/9/2021

**Joining Gans Project**\
YALL ADDIE AND ESA ARE DOING GANS!!!!!! THE TREE THING FROM THE PERSON WHO VISITED JORDANS VISUAL ANALYTICS CLASS!!! I thought the tree thing was soooo cool I am so delighted to work on this project with them. We're doing hands instead of trees, first step is making a program that can tell if a the pic is showing the left/right front/back of the hand

## 7/13/2021

**Polishing for Mel**\
Resized grey rectangle, repositioned buttons.

**Trying and failing to add a question for Ab**\
I've spent ten thousand years trying to add the were-you-surprised question after the other questions and its hard. I spent a while editing this function and nothing seemed to be changing so I COMMENTED THE WHOLE THING OUT AND STILL NOTHING CHANGED. So I guess that function is still around but not actually doing anything? Grrrrrrrrr. I'm so confused I don't get what's happening ):

**Duck**\
I need to make a duck.

## 7/14/2021

**Duck and Ab update**\
First of all, I crocheted a duck. Duck debugging is an adorable idea and I am obsessed. Second of all, I was right about the function that affected the question for Ab, the commenting out not changing anything must have been a fluke of not saving or something. I did finally get the question added with a slider and in the same place as the first question and everything.

Bugs to fix for adding all the pages for Ab**\
* If you click the "ready to see the question" button while the surprise question is being asked, the first questions show up too. - fixed
* The next button is always there, it should only show up when they're done with all the scenarios
* The line underneath the "ready to see the question" button disappears often
* The surprise answer should reset every time, right now it shows up again as whatever their last answer was
* Rn 8 scenarios show up, it should just be our 3 - fixed
* This visualization doesn't show up for the last scenario? - fixed

## 7/14/2021

**Learning gans, finding bugs**\
Today I read up on gans and worked on the stuff above for Ab. And I helped someone find a bug they were struggling with! That was fun, I like debugging.
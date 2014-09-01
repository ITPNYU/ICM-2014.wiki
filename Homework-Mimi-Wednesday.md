### Guidelines
A big part of learning at ITP is learning from each other. So share your work and in exchange you'll get to see everyone else's!

1. Do your assignment.
2. Contribute a question.
3. Post documentation. Something visual + your code. e.g. Blog post with code, screenshots, video, or [a web version](#js) of your sketch. 
4. Place a **copy** of your sketch folder in our class' shared dropbox folder. (Look for it in email.)

## Week 1
* SET UP:
   - [Downloading Processing 3.0](http://www.processing.org/download/) 
   - Sign up for the [ITP ICM Google Group](https://groups.google.com/a/itp.nyu.edu/group/icm) 
   - Sign up for our [ICM Section's Google Group](https://groups.google.com/a/itp.nyu.edu/group/icm7-fall-2014)
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.
   - Accept invite to share Dropbox folder.

* DO: 
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use only 2D primitive shapes – arc(), curve(), ellipse(), line(), point(), quad(), rect(), triangle() – and basic color functions – background(), colorMode(), fill(), noFill(), noStroke(), stroke(). Remember to use size() to specify the dimensions of your window.

* READ AND WATCH:
   - [WATCH VIDEOS](http://icm.shiffman.net/): 0.5 and 3.0 through 4.3 
   - Chapters 1-2 from [Learning Processing](http://www.learningprocessing.com).
   - Chapters 1-3 from [Getting Started with Processing](http://my.safaribooksonline.com/9781449379827?portal=oreilly&cid=orm-cat-readnow-9781449379827)
   - [Try Examples](https://github.com/shiffman/LearningProcessing)
   - Casey Reas [Eyeo 2012 talk](https://vimeo.com/45851523) on Chance Operations.

* ASK QUESTIONS: Contribute at least 1 question below. (Name optional.) 

### Questions | [Examples](https://github.com/ITPNYU/ICM-2013/wiki/Examples-Questions)
* Your question here.

### Add Your Homework
* Carl Junior -- [A Red Square](http://itp.nyu.edu/~dts204/icm2011/week1/).
* 

### Links from Class
* [History of Programming Languages Timeline](http://oreilly.com/news/graphics/prog_lang_poster.pdf)
* [Shadow Monsters by Phillip Worthington](https://www.youtube.com/watch?v=g0TOQo_7te4)
* [Robert Hodgin](http://roberthodgin.com/)
Assignment: Create your own screen drawing: self-portrait, alien, monster, etc. Use only 2D primitive shapes – arc(), curve(), ellipse(), line(), point(), quad(), rect(), triangle() – and basic color functions – background(), colorMode(), fill(), noFill(), noStroke(), stroke().  Remember to use size() to specify the dimensions of your window.  Feel free to use your prior programming experience using variables, loops, etc. where necessary.  But embrace the constraint of a static drawing for this week.

***
## Processing on the Web - Javascript
   * JavaScript mode in Processing is a nice magic trick that allows you to run a Processing sketch in a web browser. However, there are lots of reasons why it may not work from obvious ones like _no third party libraries_ to less obvious ones like _no functions with the same name as a variable_.  To make matters worse, some of Processing's 2.0 API is not implemented for JS.  Use JavaScript mode cautiously and don't let it get in the way of the important stuff like just making what you want to make. [Instructions for JavaScript Mode](JavaScript-Mode-Instructions)
   * Just to make things even more confusing, we are teaching something called [p5.js](http://p5js.org/). p5.js is a JavaScript library that starts with the original goal of Processing, to make coding accessible for artists, designers, educators, and beginners, and reinterprets this for today’s web.  p5.js is a framework you want to use if you want to write your code natively in JS whereas processing.js is something that will translate your code behind the scenes for you.
<a name="js"></a>

Welcome to the Scriptbots project - GhengopelALPHA (Julian Hershey's) fork - wiki!

**What is Scriptbots?**

![](http://i.imgur.com/9USoBQY.jpg) (Julian's v12-25-13 pictured)

Simply, ScriptBots is an open source artificial evolution simulation, written originally by Andrej Karpathy, modularized by Casey Link, and continued by Julian Hershey.

The basics of the sim are a large physical 2d space (the World) wherein bots can interact with the world and each other, and attempt to persist. Each bot has a health bar, in the range [0,2], that allows them to continue operating. Their behaviors are widely varied, and are dictated by the Brain, a single-layered  recursive network of Boxes. These boxes forward information (in the form of floating decimal values) from the inputs, thru various biased, weighted, damped, and stickied connections, to the outputs, which directly control the bot's movement and interactions.

Each bot also has many physical characteristics which may modify its chances of survival. Mutation rates, temperature preference, lung type, radius, metabolism, stomach type, and spikes all contribute in their own way to ensuring a bot's, or its species, survival. As you might have guessed, the survival of a single bot is not the end-game here. Each bot has the ability to reproduce, copying its variables and brain, with the occasional mutation, to two children. Bots can do this asexually or sexually, depending on several conditions, including species similarity and the "give" output being active.

![](http://i.imgur.com/MdcSyLk.png) (Julian's v1.2-alpha pictured, with GUI menu and agent HUD)

Random events and chance are a huge factor in this sim, so don't expect a consistent performance. Some runs you might get a huge population bloom and bust, others you might have a meager, but constant, 70 bots running around. The effects of natural selection are best observed over the long run, so the program has been optimized to try to produce the latter.

Finally, ignoring the user is the last thing we want to do. With this version you have the ability to delete any bot you wish, provide input to selected bots with the spacebar, or take direct control with the WSAD keys. In future versions, insta-healing, manual copy, and food seeding will also be features available to the user, so that you can take part in your own version of artificial selection if you so wish.

As said, Scriptbots is open source, and ideas are welcome! If you know a bit of C++, or even if you're just starting out coding, this is a great project to get involved in! Join us on our [Google Groop](https://sites.google.com/site/scriptbotsevo/home) for discussion with the other developers, ask for or look up general information, or just tell us about your experiences with Scriptbots. We'd love to hear from you!

[**Get compiled executable versions**](https://github.com/GhengopelALPHA/scriptsbots/wiki/Downloads)

**How to Install** (WIP)

[**Using Scriptbots**](https://github.com/GhengopelALPHA/scriptbots/wiki/How-To-Use-Scriptbots)

![](https://3e7ddab5-a-62cb3a1a-s-sites.googlegroups.com/site/scriptbotsevo/home/botscreen.PNG?attachauth=ANoY7cqrXaF1w9GeyiCjAc4FQy1D-QLWerLOyT3mdwxUpS041Svu4HlkF508WHjipe5Jwji0j8JNjYjGiov4XxNpDHroKjc6NcGLu7wdq9-C4syz9u-DuSr1QsEuBvLFAnB4xDQPp7Z2XWG8PBdYVqO9NK-p2RuAhQumYPrV8hic9w4AS5FjAZjju5UBnD7DMXTDF1P1TXdSLvOstWODAPZFmh8S_h_3agF-0yV3r1ew7WHEDeyzlso%3D&attredirects=0) (Karpathy's v1.4 pictured)

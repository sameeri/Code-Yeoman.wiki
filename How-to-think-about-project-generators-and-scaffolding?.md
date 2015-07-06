Well, you are soo hungry and you love Chipotle. Weather's just great today and you want to walk down to the local chipotle. A nice burrito bowl with some chicken and fajitas and some gauc on the side is what you want today!
The local store guys are so nice. They shout "Welcome to chipotle" as soon as they hear the door go 'ding'.
And there's a nice lady with a huge smile when you are at the counter. After exchanging pleasantries, a series of questions are put forward.

Lady: "What would you like today, honey?"
You: "Fahita burrito bowl"

Lady: "Is this for here or togo?"
You: "Togo ma'am. Thank you!"

Lady grabs a bowl and an aluminium lid to go with it.

Lady: "White or brown rice?"
You: "I would love some brown rice, please."

Lady puts some brown rice in the bowl.

Lady: "Black or pinto beans?"
You: "Black beans would be great."

Lady puts some black beans in the bowl.

Lady: "What kind of meat?"
You: "Chicken"

Lady puts some chicken in there as well.

Lady: "And you said you wanted a fajita bowl, right?"
You: "Yes ma'am!"

Lady puts some veggies in the bowl, shouts to the tall guy behind the counter and says.. "Mike, can we have more fajitas please? Thank you!!"

Lady passes the bowl to the girl standing next to her. 

Girl: "mild, medium or hot?"
You: "All three please!"

Girl wants to confirm. Not everyone asks for all three.

Girl: "All three?"
You: "Yeah!"

Girl: "Any cheese, lettuce, sour cream for you today?"
You: "Just a little cheese will be fine."

Girl: "Anything else for you today?"
You: "Could i have a side of gauc?"

Girl: "Sure can."
You: "Thank you!"

Girl writes "CF" on the aluminium lid.

Girl passes the bowl to the guy at the counter. 

Guy: "A Chicken Fajita bowl and a side of gauc. Any chips or drink today?"
You: "Just water will be great! Thank you sir."

Guy: "That will be 9$ please."

You pass on the cash.

Guy: "Do you want your receipt today?"
You: "No. I'm fine." 

Guy: "Would you like a bag for your bowl today?"
You: "Please!"

Guy puts the bowl, the side of the gauc in a big brown bag, give you a water cup and you smile and leave.

You go home, turn on the TV, switch to Netflix, put the latest comedy and start eating!! Well, that's Awesome! :)

Any food chain such as Chipotle, Qudoba, Subway, Quizznos.. have a format such as this one that build up something for you by asking you some questions and allowing you to choose from options and answer.

Imagine you starting off a new project. Any new project has setup overhead. You need to setup the project, the files, the directory structure, the build process, choose a client framework(may be you want to do some MVC?), a server framework, some kind of db provider, the testing frameworks.. etc

So much overhead when you actually think about it and if you are one of those people spinning off small projects (microservices, maybe?) you are repeating yourself more often than not. Automating sounds great in such a case.

We could come up with a model that mimics these [fast casual restaurant](https://en.wikipedia.org/wiki/Fast_casual_restaurant). 

Someone wants to build a project. You ask them questions. They respond with answers. You build out a project structure for them.

Well, what's the advantage?

Many!

* Eliminates project setup overhead, and saves time.
* Your developers feel cool. Instead of copying, you are asking them questions. They feel important.
* Setup is consistent.
* You can incorporate best practices for code organization, build process etc. 
* All projects would feel consistent.
* You can provide helpers for introducing a new controller, view, model, test etc.
* You can template out so much that all your best practices can be documented at one place.

Neato!

The `generators` idea is so simple, yet so powerful & effective.

It was first made popular in [Ruby on rails](http://guides.rubyonrails.org/generators.html) framework.

The JS community adopted this cool strategy of project scaffolding and scaffolding project items. This is not a new idea. Even editors such as Visual Studio, and Eclipse, have scaffolding and templating built inside them.

The JS community today has a couple of choices.

* [Yeoman](http://yeoman.io/)
* [Slush](http://slushjs.github.io/#/)

Both derive from the `generator` idea. A `generator` is just what it says it is. It generates. Most specifically, project files and such. Hidden behind the scenes of generators are templates. And it all starts with asking questions. :)


> The wise man doesn't give the right answers, he poses the right questions. - Claude Levi-Strauss
















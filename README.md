## Software Requirements
The Gaming Room software design project.

The Gaming Room and Software Requirements:

The Gaming Room wanted to take Draw It or Lose It beyond one operating system so players would have more options for how they accessed the game. A web based version made the most sense for that because it could work across different devices without creating a completely separate application for each one. The server would still handle the main game information behind the scenes. Games, teams, and players also needed their own IDs and names, with checks in place so the same information could not be added more than once.


What I did well:

One thing I think I did pretty well was not treating every operating system like it would work the same way. I compared Windows, Linux, macOS, and mobile devices and looked at what would actually matter if the application was running on them. Memory and storage were part of that, but so were security and how much work should happen on the server compared to the client. Once all of that was laid out, it was easier to see why one setup made more sense for The Gaming Room instead of just picking a platform and trying to make it fit.


How the Design Document Helped With the Code:

The domain model helped me understand the code more than I thought it would. Seeing Game, Team, Player, Entity, and GameService laid out together made it easier to see what connected to what instead of trying to figure it out while looking through the code. It also made the Singleton pattern make more sense. GameService only needs one instance because that same service is responsible for keeping track of the games. Having that figured out in the design first made the code a lot easier to follow later.


What I Would Revise:

If I went back through the document, I would probably spend more time on some of my recommendations. A few of them could have been more specific about why I was recommending something and exactly which requirement it was solving. I would also go deeper into security. Authentication and permissions were already part of the design, but there is more I could say about protecting the information moving between the browser and server once the application is actually being used.


Interpreting the User's Needs:

A big part of the project was not just asking what could be built, but what would actually make sense for the people using it. The Gaming Room did not want players stuck using one type of computer, so designing around a web based client answered that problem without making the development team maintain several completely different versions of the game. Keeping the important information on the server also gave the application one place to manage it. That matters because software can technically work and still be a bad design if using it is inconvenient or it misses the reason the client wanted it in the first place.


My Approach to Software Design:

My approach was basically to break the problem apart before trying to solve all of it at once. I started with what the client needed, then worked through how the classes connected, what belonged on the client or server, and what platform made the most sense for running everything. I would use that same approach again. The UML diagrams and design patterns actually helped me slow down and think through how everything was supposed to connect before I started worrying about the code itself. Comparing the different platforms helped too because it brought up problems I probably would not have thought about until they were already causing issues. That made me realize how much easier it is to deal with those decisions during the design stage instead of trying to fix them after the application is already built.

## Academic Background

Completed as part of CS 230: Operating Platforms at Southern New Hampshire University (SNHU).

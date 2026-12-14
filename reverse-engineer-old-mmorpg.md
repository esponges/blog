I reverse engineered most of my favorite videogame from my youth with Claude, and I learned more about software than I expected.

It's Dark Age of Camelot, a 2001 MMORPG. It was never as big as World of Warcraft, not even close, so I guessed few people were working on it and I could help keep it alive a bit longer.

I've been interested in game development since I was a small kid who didn't know I would become a software engineer. I ended up in web development, and my only contact with games was a few books that showed me how hard they are to build. Today, anyone with curiosity and tokens to burn can grab the game they love and see how it works.

My goal was to make the game playable in any browser. Claude Opus 5.5 made the game dev decisions I didn't understand, and I made the ones I knew, like infra and frameworks. Soon I had a proof of concept running on my laptop without writing any code myself.

I kept adding features, but the PoC high started to fade away because I was prompting Claude to build on my behalf and I wasn't learning anything.

To make it interesting again, I started learning how the game works under the hood: client side movement, prediction, collision and state management. I connected each idea with something I knew from web development. The server holds the real game state, and the client shows your movement right away as a prediction, similar to optimistic updates in a web app. Later the server confirms or corrects it, and that step, server reconciliation, was the hardest part for me. Luckily, agents are patient, and Claude explained it with analogies, diagrams and animations as many times as I needed.

Then I had my Eureka moment, and things I couldn't understand as a player, like lag and server load, started to make sense. For each bug, Claude fixed it and I kept asking questions until I could explain why it happened. Some questions took me into very interesting rabbit holes. I couldn't fix most bugs myself, and I ended up with a lot of respect for game developers.

I'm taking two lessons back to my job. First, I now treat server state as the source of truth in any app where many users change the same data. Second, the language matters for performance. Go and its goroutines let one server handle hundreds of players acting in the same zone at once.

My version got close to the original, but then Claude started refusing to work on existing games. I could continue with the fan projects that rebuilt the server (all my respect to them), but I already learned a ton.

I can't think of a better time to be curious. Topics that used to need years of study are now open to anyone with an LLM, enough questions and patience. I keep wondering what Da Vinci would have done with these tools. Would he have learned even more, or would easy knowledge have made him lazier? For me, the only thing left is to keep exploring, tinkering and learning. That makes me feel alive, and a little less anxious about AI replacing me.

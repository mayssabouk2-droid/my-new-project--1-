# my-new-project--1-
building ai cours project 
Markdown

# A chatbot as a friend

## Summary

This Building AI course project, A chatbot as a friend, is about what happens when people treat an AI chat bot like a real friend. A chat bot can answer questions and sound polite, yet it has no real feelings, cannot truly care back, and cannot replace real friends, family, or mental health support. To make this idea concrete, I replaced old starter code with a short Python example called check_boundary(), which shows a reminder when someone uses "friend" mode or chats for 15 minutes or more.

The README is split into clear parts so it is easy to scan: Summary, Data sources and AI methods, Challenges, What next?, and Acknowledgments. I did not collect real user data or scrape live websites. Instead, I used course prompts, general wellbeing guides, and AI-drafted text that I read and checked myself. In Challenges, I explain that basic timers are easy to skip, cannot help in a crisis, and still carry privacy risks or bots that always agree.

In What next?, I outline an idea for a polite pop-up inside a chat app that asks users to take a break and shares local help links. Building that version would take clearer writing, safety testing, privacy-first coding, and input from counselors, everyday users, and privacy experts. I also added simple steps to paste the finished README into GitHub and save it so the project is ready for review.

## Background

* problem 1: a chatbot does not have real feelings, care,... like a real person
* problem 2: relying on AI too much can make it harder to keep real friendships
* problem 3: people can get confused about what AI can actually do compared to a real friend

## How is it used?

Pick a goal: choose why you are chatting 
check boundries: keep AI as a tool, not as a real friend
Move offline: en with small real-world step like texting, calling,...

when & where: 
late night, when friends are unavailable
stressful moments at home, work,...

users & needs: 
users/ student: honesy limits with no fake feelings
lonely people
friends 

![robot and woman sitting across from each other at a cafe table](0_sgXgIFKCb3ry6-UB.png)

def check_boundry (minutes: int, mode: str) -> str: 
 if mode=="friends" or minutes >= 15: 
  return "reminder: AI is a sounding board, not a friend. Reach out to a real person."
 return "Quick check-in active."

   # write your solution here

 
      print(check_boundry((20, "friend"))


## Data sources and AI methods

this README does not collect real user data. it uses existing articles,... to explain limits on using an AI chatbot as a friend: 
*mental health: general articles from groups like APA ans WHO on healthy limits and online friendships. 
*cours material
*AI help: An AI assitant helpes write simple text, make the exercise a bit easier to understand.
 
| source or method     | Description |
| elements of AI course starter | hardcore sample arrays and README template |
| mental health & welbeing guides     | General advice on AI limits and real friendships   |
| AI writing  | drafted with AI help    |

## Challenges

this project does not solve loneliness, replace real friendships,... 
dimple rules like check_boudnry cannot read real emotions. 

## What next?

it could be a polite pop up in a chat app that tells you to take a break and show local help links: 
*skills to learn: writing kind messages
*people to ask: everyday uusers to test it and privacy experts

## Acknowledgments

* course material
* boundary logic
*digital-wellbeing context: general public disscusions on healthy AI boundaries and real support. 

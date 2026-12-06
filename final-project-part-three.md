| [home page](https://cmustudent.github.io/tswd-portfolio-templates/) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# The final data story
**[Follow the Stars: BGSO Leadership Data Story (Shorthand)](https://carnegiemellon.shorthandstories.com/follow-the-golden-road/index.html)**

Interactive Year at a Glance (also embedded in the story): [BGSO Year at a Glance](https://sstreet-12.github.io/sheyla-street-portfolio/viz/year-at-a-glance.html)


Text here!

# Changes made since Part II
Since Part II, I added two new visualizations and refined the existing two. The biggest change came straight from my interviews: three of four reviewers were confused by Step 6, the club network at the end of the Resource Map. This step looked differently from the other steps. Instead of forcing it to fit, I removed it from the Resource Map and gave partnerships its own visualization, the Partner Constellation. It places BGSO at the center and its 11 partners on rings: the closer the star, the more often we collaborate. The key separates CMU organizations from external partners.

I also built an interactive Year at a Glance website that maps 28 events across 12 months. I deliberately started it in March with the E-Board election and handoff process as that would have been a super helpful framing for me when just taking leadership. Viewers can click any month, or filter by handoff/planning or partnerships. I also embedded this feature in my Shorthand story.

Together, the four visuals now answer the four questions a new leader has: *when* things happen (Year at a Glance), *who* to meet (Resource Map), *who* we work with (Partner Constellation), and *how* we're funded (Money Map). My story order follows that same logic, moving from the big picture to people, partners, and money.

## The audience
My audience is the **future BGSO E-Board** and our **general body members**. In spring 2026, BGSO nearly disappeared: the outgoing board was graduating, no election had been held, and there was no handoff. I rebuild the board on my own over the summer. As one interviewee pointed out, two year graduate programs mean constant turnover, so this is not a one time problem; it could happen every year.

Each map gives the next board a concrete action:
- **Year at a Glance:** hold the election in March, shadow the outgoing board through May, and plan over the summer.
- **Resource Map:** meet the faculty advisor, alumni advisors, and funding offices between May and September, and finish required trainings by the deadline listed.
- **Partner Constellation:** reach out to our closest partners over the summer to plan co-hosted events, ask questions, and learn from their processes.
- **Money Map:** create a budget based on available/likely funds and plan events around funding we have already secured.

For general body members, sharing these maps openly builds **transparency**: everyone can see where our money goes, who we partner with, and how leadership is passed on.

My interviews shaped adjustments for this audience. Reviewers outside BGSO did not recognize our acronyms, so I spelled out every organization's full name. They questioned the order of steps, so I reordered the Resource Map by calendar month and added dates. They found the visuals text heavy, so I cut words from the maps and moved details into the Shorthand text and the interactive version.

## Final design decisions
My main goal was to make the story digestible, reusable, and specific enough to act on but general enough to last for years.

- Reusable year structure: For the Year at a Glance, I organized events by month rather than by exact date, so future boards can keep the same structure each year and update a short list of events.
- Intentional color: Following the course principle of not overwhelming the viewer, gold highlights what matters and gray fades what doesn't (ex: pending Giving Day funds and months that don't match user's chosen filter). Only two accent colors mark the leadership cycle: purple for handoff (March–May) and green for planning (May–August).
- Position over size: On the Partner Constellation, I first used star size to show how often we partner. Then realized this was not an effective strategy since people judge area poorly. Hence, I decided to make every star the same size and let distance from BGSO carry meaning.
- Less is more: I removed star numbers, extra legend items, and full names from the diagrams. I kept acronyms near stars and full names in a key to keep it organized.  
- A consistent look: All four visuals share the same hand-drawn, colored-pencil style, gold stars, and cream "paper" background.

## References
- Carnegie Mellon University, Office of Student Involvement & Traditions. [Forms and Meeting Requests](https://www.cmu.edu/student-affairs/sit/student-org-resources/forms.html#finance).
- Carnegie Mellon University Student Government. [Joint Funding Committee: Funding](https://www.cmu.edu/stugov/sbvpf/funding.html).
- BGSO internal records (event calendar, budget, contacts, transition notes), 2026–27. These are private; recreated public versions are available here:
  - [bgso_resource_map.csv](https://github.com/sstreet-12/sheyla-street-portfolio/blob/main/Data/bgso_resource_map.csv)
  - [bgso_money_map.csv](https://github.com/sstreet-12/sheyla-street-portfolio/blob/main/Data/bgso_money_map.csv)
  - [Data README](https://github.com/sstreet-12/sheyla-street-portfolio/blob/main/Data/README.md)
- Fonts: [Gochi Hand](https://fonts.google.com/specimen/Gochi+Hand) and [Patrick Hand](https://fonts.google.com/specimen/Patrick+Hand), Google Fonts (SIL Open Font License).
- Background photo on Shorthand: BGSO Official Logo.
- Use of BGSO internal data was approved in advance by Professor Goranson.

## AI acknowledgements
I used Claude (Anthropic) to:
- beautify my original hand drawn sketches of the Resource Map. It also helped me reproduce the same sort of sketch for the Money Map and Partner Constellation.
- code the interactive Year at a Glance website, based on the data and repeated rounds of my own critiques;
- troubleshoot GitHub links and plan my one minute presentation script.

All data, events, partners, design direction, and final decisions came from me and from my experience as BGSO President.

# Final thoughts
This project became more than a class assignment: it's a practical tool BGSO can hand to every new board. I was most excited about the Year at a Glance, because making it interactive let me include all of our events without cluttering the page, and because future boards can update it each year.

If I had more time, I would:

- test the final version with current BGSO E-Board members, whose feedback was still pending;
- add our Giving Day results to the Money Map;
- build campus resource map, showing where offices like CSDI and Student Involvement are located; and
- turn these visuals into an onboarding packet for the 2027-28 E-Board after the March election.

My closing message is the same one I'd give any student organization: follow the stars (steps) early and often. Use your resources, plan ahead, and collaborate.

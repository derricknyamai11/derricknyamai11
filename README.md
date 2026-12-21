# Derrick Okoth

**Technical founder · Founder & CEO of [Nyamai Nexus Group](https://www.nyamainexus.com/) · Nairobi, Kenya**

I work on the moments when one team makes a promise that another team has to keep. A shop accepts an order. A writer delivers a revision. A service provider receives a request. In each case, the software needs to make clear what happened, who acts next and what to do if something goes wrong.

## What I’m building at Nyamai Nexus

I’m building reusable software for African businesses that need their existing tools to work together. Our [engineering work](https://www.nyamainexus.com/services) starts with systems integration, application modernization and workflow automation. I’m particularly interested in two problems.

### Retail ordering · Prototype in development
A jacket can be on the shelf and already promised to an online buyer. I’m working on the rules that separate physical stock from available stock. Local checks with sample orders covered stock reservations and repeated checkout requests. My next question is how a shop should recover from an expired hold while a buyer is still on the way.

**Stock example** · One jacket, two buyers. Here’s the rule I test using sample orders.

| Event | On the shelf | Held for pickup | Available to sell |
| --- | ---: | ---: | ---: |
| Shop opens | 1 | 0 | 1 |
| Online buyer reserves it | 1 | 1 | 0 |
| A second buyer tries to buy it | 1 | 1 | 0 |
| The hold expires | 1 | 0 | 1 |

[Explore portfolio projects](https://portfolio.nyamainexus.com/#projects)

### Document search · Under evaluation
When someone asks when an agreement renews, they need to see the clause behind the answer. I worked on search navigation and document review. The workflow uses rules for classification. To evaluate AI-assisted extraction, I’d include agreements with no renewal clause and check whether the system invents a date.

## Independent projects

These are personal engineering projects, separate from Nyamai Nexus’s commercial offers.

| Project | What I worked on | Stage |
| --- | --- | --- |
| **OMBI** | I started OMBI for people in Kilifi who need to find local service providers. The design follows a request from the customer’s description through provider response and follow-up. | I’ve implemented a substantial part of OMBI. Development is temporarily paused. |
| **Writing marketplace** | I worked on navigation across the ordering and account screens. The server calculates the order total. The workflow keeps delivery separate from customer approval so a revision can return to the writer. | The October 2026 milestone reached a protected preview. |
| **Community health software** | I worked on search recovery and registration workflows, including what happens when a session expires. I separated form behavior from page state to make it easier to test. | Prototype with local software tests. Clinical performance has not been established. |

## How I work

- **Application engineering.** I use React for interfaces and Python or JavaScript for services. I trace a request across the interface, API and stored record before deciding where a rule belongs.
- **Data and operations.** Physics trained me to question assumptions. In analytics work with Python and Excel, that means checking what each row represents before counting it.
- **Commercial delivery.** International trade and travel operations taught me how missing documents, revised quotes and handovers affect the person waiting for an answer. Those experiences shape the failure cases I test.

I’d like to hear from operators and engineers working on retail fulfilment, document review or service marketplaces. What does your team still have to reconcile by hand?

[Portfolio](https://portfolio.nyamainexus.com/) · [Nyamai Nexus Group](https://www.nyamainexus.com/) · [Email me](mailto:derrick@nyamainexus.com)

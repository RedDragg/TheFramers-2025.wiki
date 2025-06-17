## Introduction
Welcome to the TheFramers-2025 wiki! Follow along our process of creating a new concept and prototype for the data and content of the Framed Framed archive.

## 👩🏼‍💻 The team members

The team members of the project and their roles during.

#### [Abby de Best](https://github.com/abbydebest)
* Front-end development
* Code conventions agent
* Note taker & writer of this wiki overal process

#### [Elton Irokromo]()
* Front-end development
* Crazy code inventor

#### [Kim van Zuilen](https://github.com/kimvz19)
* Front-end development
* Figma / proces queen

#### [Laurens Mudde]()
* Back-end development
* Data agent

## 🎞️ Week 1

### FRAMER FRAMED Debrief
_Mon 12th May_

During our first appointment with the client we went though the debrief of the assignment and asked our questions. We were presented with two assignment options. 

#### A debrief of the assignment options and their requirements:
<details>
<summary>1. Wordpress mirror</summary>
A mirror website of the current wordpress website tailored to a specific target group. Using wordpress plugins and achieving all WCAG requirements.
</details>

<details>
<summary>2. Archive database</summary>
A new way of disclosing the data from the archive database for a specific target group. Using the archive database API and achieving all WCAG requirements.
</details>

<details>
<summary>The questions we asked</summary>

* Introduce ourself
* Do we have to use WordPress or can we use GitHub for our coding?
* How and when will we receive access to the database?
* Who are the target group? The usual users?
* Would you like the website to be just accessible as in usable, like the WCAG guide requires, or do you want the website to be accessible as in fun and an experience similar to a what an 'average' user experiences?
* What is the purpose of the website?
* Are there design guidelines we have to follow?
* Do you have examples of existing products that resemble with your desired outcome?
* Can you send us the presentation?
* On which they would you like to meet every week for the progress of the project?
* How should we contact you when we have questions?
</details>

<br>

### Code review #1

During our code reviews we mainly presented the different assignment options and our thoughts on them. But we also discussed tools, techniques and ways to work together efficiently and well structured.

#### To our individual code reviews #1

🤠 Abby: <a href="https://github.com/RedDragg/TheFramers-2025/wiki/Product-Biografie-%E2%80%90-%F0%9F%A4%A0-Abby#-code-review-1" target="_blank"> code review # 1</a>

👀 Elton: 

✨ Kim:

🕹️ Laurens:

<br>

### Design review #1

During our first design review we mainly discussed the objective of the assignment and our learning objectives.

#### To our individual design reviews #1

🤠 Abby: <a href="https://github.com/RedDragg/TheFramers-2025/wiki/Product-Biografie-%E2%80%90-%F0%9F%A4%A0-Abby#-design-review-1" target="_blank"> design review # 1</a>

👀 Elton:

✨ Kim:

🕹️ Laurens:

<br>

## What we did
### Debrief assignment

To start, we went through the two different project options as a group. We initially decided to develop the first assignment, but after further reviewing this option with our lecturers and thoroughly discussing it ourself, we decided it wasn't suitable as a master thesis for web & development. 

The first assignments requirements with the shortcomings and our considerations and thoughts:
1. Wordpress mirror
* pro: heavily used within the work field for clients so convenient and useful to master
* con: hard to retrieve data from and extra work
* con: have to use plugins for things that are much better to use native code and build in functionalities for(such as screenreaders), makes the prototype dependent on the lifetime and functionality of a plugin
* con: have not worked with before, takes time to learn
* con: whole minor was about custom code from scratch and making dynamic websites

The only way to make it suitable for our master thesis was to reframe it into a website mirror with an experience tailored to a specific target group, so focused on human interaction design. All together we decided to take on the second, because we liked the idea of working with the archive data and having more creative en technical freedom, but still tailoring it to a specific target group and focusing on accessibility. Also, because reframing the first assignment would make the workload just about as much as the second one.

<br>

### Data review

Together we took a look at the different data, data types and endpoints we could find.

The URL's with endpoints:

🔗 Everything from 2024: https://archive.framerframed.nl/api/get-by-year/2024/0/143

🔗 Data by id: https://archive.framerframed.nl/api/node-by-id/e1906cf4-f53a-4811-a139-c242c5b73731

<br>

### Set up code conventions and Git usage

After our first code reviews we decided on some code conventions and methods and techniques to use during our project:

## 🤎 Code conventions
### HTML
* Semantic HTML code
* The rule of least power
* Use framework Liquid

### CSS
* The rule of least power
* Use CSS file per feature(base, typography and features)
* Organise CSS with comments like this:

```
/* ///////////////////////////// */
/* 🪩🪩🪩 CSS PART ALL CAPS 🪩🪩🪩 */
/* ///////////////////////////// */
```

* Use Kebab-case
* Use CSS nesting
* Clear and specific class and id names
* Class and id names in English
* Use clamp() if possible and @media-queries
* Use tabs for spacing from baseline
* /* 🔗 SOURCE: Using icon voor links/sources

### JS
* Use CamelCase 
* Use arrow function
* JS function written in two lines, describing the function
* Use consoleLog() with every function
* Use Tiny Http and Node

### GitHub
* Use page and feature branches
* Commit and push messages with description of what code and functions changed 
* Use pull(merge) requests to review each others code before merging branches
* Use the issues board, with labels and types(feature, bug, priority)
* Use the project board, with labels and types
* Write ReadMe in English

### 🔧 Tools
Editor: Visual Studio Code

Templating framework: Liquid.JS

Node

Design: Figma

<br>

### Target group

To decide our target group, we choose between users with a visual- or mobile impairment or a cognitive disorder. Hence, we all recently designed for users with a visual or mobile impairment, we choose a new target group for us, with a cognitive disorder. Also, it is a frequently occurring disability, that is also much overlooked in webdesign and development and looking at the current Framer Framed website, with an overload of information and unusual navigation, a suitable target group. After our research(see right below) we decided to focus on two specific disorder, ADHD and autism. This to keep the group more concise and easier for us to focus on.

<br>

### Research
Everyone choose two or three specific cognitive disorders to do research on

**To our individual research**

🤠 Abby: <a href="https://github.com/RedDragg/TheFramers-2025/wiki/Product-Biografie-%E2%80%90-%F0%9F%A4%A0-Abby#target-group-research" target="_blank"> Research autism & dyslexia</a>

👀 Elton: 

✨ Kim: 

🕹️ Laurens:

<br>

### Concepts

We then started on generating concepts for the website tailored to the target group. Everyone came up with one or multiple concepts based ont their research and a first small design in the form of a sketch.

**To our individual research**

🤠 Abby: <a href="https://github.com/RedDragg/TheFramers-2025/wiki/Product-Biografie-%E2%80%90-%F0%9F%A4%A0-Abby#target-group-research" target="_blank"> Abby's concept</a>

👀 Elton: 

✨ Kim: 

🕹️ Laurens:

<br>

### Decide concept

After pitching our concepts to each other, we decided to go with Kim's concepts, first the archive folder concept and the blueprint maps as a second concept. This because, we liked the realistic and logical way of navigating in both concepts. Which we though would be clear for our target group, whom prefer predictiveness.

**To our individual concepts**

🤠 Abby: <a href="https://github.com/RedDragg/TheFramers-2025/wiki/Product-Biografie-%E2%80%90-%F0%9F%A4%A0-Abby#first-concept" target="_blank"> Abby's concept</a>

👀 Elton: 

✨ Kim: 

🕹️ Laurens:

## 👩🏼‍💻 Week 2
### FRAMER FRAMED Data 
_Mon 19th May_

During our second meet up with Framer Framed we briefly pitched our research and concepts. We received the question/feedback of how this specific concept would help our target group more then the current website. 
During the rest of the meeting we discussed some additional add-ons, possibilities and how we could get access to the archive data and what we need(endpoints) in order to use the data in the website.

This resulted in a small list:
- Static pages moeten ook toegevoegd worden
- Lijstje naar Paul met welke data we willen
- Alt text AI generator and parse to json
- Goed onderbouwen waarom dit wel werkt voor mensen met autisme en adhd
- Geen breedband internet concept

After this meeting, we started contemplating if our concept suited the vision and expectations of our client. While discussing and working together on what endpoints and data we needed form Framer Framed, together with the other team, we proceeded to develop our archive folders concept. 

## What we did
### Features and requirements

To continue working on our concept and prototype, we listed everything and features(that we could think of now) that needed to be build and assigned them amongst each other.

* ** Abby**
  * General styling(with Kim)
  * UI elements(with Kim and Elton)
  * Detail page
  * View without images
  * WCAG requirements
  * Progressive enhancement
  * Dark & light mode

* **Elton**
  * Code home page folders
  * UI elements(with Abby and Elton)
  * Relations & connections
  * Progressive enhancement

* **Kim**
  * Loading/error state of drawer opening
  * Home page (overview of the content)
  * General styling(with Abby)
  * UI elements(with Abby and Elton)
  * Transitions/(micro)animations (view transitions - agreement with Cyd)

* **Laurens**
  * Access to API
  * Look at relations & connections(+ maybe conceptualise/sketch for this)
  * Find testers
  * ENG & NL

### Code review #2
**To our individual code reviews #2**

🤠 Abby: <a href="https://github.com/RedDragg/TheFramers-2025/wiki/Product-Biografie-%E2%80%90-%F0%9F%A4%A0-Abby#-code-review-2" target="_blank"> Code Review #2</a>

👀 Elton:

✨ Kim:

🕹️ Laurens:

<br>

### Design review #2
**To our individual design reviews #2**

🤠 Abby: <a href="https://github.com/RedDragg/TheFramers-2025/wiki/Product-Biografie-%E2%80%90-%F0%9F%A4%A0-Abby#-design-review-2
" target="_blank"> Design Review #2</a>

👀 Elton:

✨ Kim:

🕹️ Laurens:

<br>

### New concept
After our code and design reviews, we received quite some feedback on our concept and point of view on the project. We were still struggling with how to display the immense amount of data in a logical, information structured way. 
We realised that our initial idea, of making a website with archive folders and letting people filter through them by year, expositions and alphabetical for example, wasn't necessary more accessible. Other than that the concept was designed and tailored to the target group. 
While in fact, it is better to review the data and information architecture first and design a concept based on that.

The problem with the current archive, for the target group, lies in two things. The visual disorder(many effects, motion and no visual flow) and the disorder in navigation and information architecture. The last one, you don't really know where you are currently in the flow, what type of content you're looking at and how it's related to the rest. Based on all of these insights we decided to keep the general concept the same, but divide the data into categories for better information architecture and less information overload. These categories are based on the tags/types of Framer Framed's data. This way the data/information already gets split up and the flow is shortend and more concice.

# 🎀 Week 3
_Mon 26th of May_

### Stand-up Cyd
During this general meeting we received further feedback from Cyd on our tweaked concept, after which we weren't quite sure what to do anymore, at first.

* Niet vragen aan hem wat hij wilt zien, maar vertellen wat we aan hem gaan laten zien bij een volgende meeting
* Wireframes beter uitwerken
* Maak de flow en minder information overload duidelijk
* Wel alle data laten zien? Ik vond dit juist een goed idee en lijkt me ook goed werken voor de doelgroep
* Focussen op informatie architectuur is goed, maar kan op een betere manier
* Hoe kun je duidelijk verschil maken tussen categorieën en wat daarbij hoort/in zit

### Final combined concept

### FRAMER FRAMED meeting Wireframes

During this meeting we talked through our general process and how we shifted our point of view to better the information architecture, then showed our combined and final concept in me-fi wireframes. 

We then received some feedback and questions and the main takeaway was that they're excited about the concept and that they are looking forward to seeing the hi-fi(coded) prototype with everything in action.

What we'll show and deliver in week 4:
• Complete me-fi wireframes with functions and whole flow
• Test results and what worked and did not work in our design based on that
• Most important/main features in coded prototype
• Experiments and other remaining options in me-fi Figma prototype

### Me-fi wireframes

#### MoSCoW Pages, features, functions and requirements
**Must have**

**Should have**

**Could have**

**Won't have**

### Build the homepage
### Data and endpoints
### Filters
### Test plan preps
### Tests

# ❤️‍🔥 Week 4

_Mon 2th June_

During this meeting we've talked about the process that we made within the week. We've worked on finishing the Me-wireframes, the results of the testing, as well as the first coded web pages. The feedback on the wireframes was positive. There were some points on the use of icons and leaving away small images, which was totally understandable. Also the tip of making a animation on the logo was a pretty good idea! Further along the meeting, we talked about our learning goals and that it's important to not forget what your goals were. 

Tue 3th June

Questions for Cas:
 * Guidelines house style Framer framed?
 * Making a appointment for next thursday, Final product presentation
 * Static pages linking or new styling?
 * Monday 9th June, free or the last appointment before the deadline

<br>

### Code review #4
To our individual code reviews #4

🤠 Abby:

👀 Elton:

✨ Kim:

🕹️ Laurens:

<br>

### Design review #4
To our individual design reviews #4

🤠 Abby:

👀 Elton:

✨ Kim:

🕹️ Laurens:

# 🪩 Week 5
Mon 9th June

Thu 12th June


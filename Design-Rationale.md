## 🎀 Debriefing

The prototype that we've made is tailored for Framer Framed, a gallery located in the east-side of Amsterdam, that suits as a platform for contemporary art, visual culture, and critical theory and practice. 🔗: https://framerframed.nl/en/over-ons/

Framer Framed requested us to rethink and build the 💻 [Archive](https://archive.framerframed.nl/) website, which shows the connections of all the exhibitions, work and data collected over the years. This website is free for the public and accessible for everyone, which jumps to the point of the project. The Archive website needed a make-over to be accessible for everyone (comply with the rules of WCAG guidelines) but also specifically for one target group with a disability, while redesigning how their data was . 

**The assignment summarised:**
  * Specific target group with a disability
  * Data visualisation (no timeline & no grid view)
  * Accessibility is a MUST! (WCAG guidelines, all 50)
  * Incorporate identity of Framer Framed

**In two sentences:**

A new way of disclosing the data from the archive database for a specific target group. Using the archive database API and achieving all WCAG requirements.

## 🍘 Problemdefinition
This assignment resulted form the desire of Framer Framed to have an specifically accessible website with a new way of displaying their data and connections. 

## ✨ Our solution
As a solution to this problem we created a prototype with the following functions and solutions:
* A prototype tailored specific to people with a cognitive disorder such as ADHD, ADD and autism
* A new more structured and organised way of viewing the Framer Framed content/data split in categories, but also with the option to see all the data to keep the natural browse and explore feel of the already existing archive Framer Framed website
* So better information architecture of the huge amount of data, that reduces the information overload
* Improved navigation with the use of breadcrumbs, this way the user know better where they are located within the website and doesn't feel like they are lost(which was the case before, on the archive Framer Framed website)
* A alternative 'text/table first' view for users that prefer a super structured way of seeing the information
* Relations to projects and events integrated as a 'second step' or secondary information
* Customisable preferences for users to adjust the text sizing and spacing

<img width="678" alt="Scherm­afbeelding 2025-06-13 om 00 40 49" src="https://github.com/user-attachments/assets/9b92ad21-5493-4f3f-9ada-c9f66406279f" />

<img width="674" alt="Scherm­afbeelding 2025-06-13 om 00 40 59" src="https://github.com/user-attachments/assets/f85bafc1-d03b-49f8-995a-6ace27781df0" />


## 👩🏽‍💻 Our code explained

**Home page - All Category**
(Default home page)
<br>
This page consists of all the Categories in the Archive API. The reason for de default home page, was controlled by our test persons. They gave us feedback on why they preferred this lay-out more. It's because of the organization of the data in the categories! Each category card consists of:  
- The numbers of projects
- The category : each category has a different color!
- 6 images

In total we have 10 categories. The categories consists of 6 images, not 1 not 2 but 6, because of the variations in the works of art. We don't want to overload the users so 6 is the perfect amount. This was also giving as feedback from our test persons. If you click on a category, you will be linked to the _archive page_. 

<img width="500" alt="Scherm­afbeelding 2025-06-13 om 00 02 19" src="https://github.com/user-attachments/assets/de07d93e-a250-48f1-89f8-1f979552b423" />

<br>

<img width="400" alt="Scherm­afbeelding 2025-06-13 om 00 12 43" src="https://github.com/user-attachments/assets/70fdb5e1-f389-4f5e-93d2-22c4f086324e" />

<br>

<img width="350" alt="Scherm­afbeelding 2025-06-13 om 00 02 55" src="https://github.com/user-attachments/assets/8e3b10c2-0f9c-43d7-857a-7d213b57ebe8" />

<br>
<br>
<br>

**Home page - All Data**
<br>
This page consists of all the data in de Archive API. For each data is a card with the basic content : Img, Title & Category. The reason for this design is : minimalist, clean lay-out and all the important information is available. <br> It was very important for the home page to have a good overview of the content, but in a simple and easy lay-out. If you click on a card, you will be linked to the _detail page_. 
<br>
<br>
If you :hover over a card, the z-index will be 3 to give the user feedback on which card their selecting. The card will be standing infront of the other cards.


<img width="500" alt="Scherm­afbeelding 2025-06-13 om 00 01 46" src="https://github.com/user-attachments/assets/1365a210-b4bf-4986-a4f6-8ecae69061ec" />

<img width="400" alt="Scherm­afbeelding 2025-06-13 om 08 14 55" src="https://github.com/user-attachments/assets/30f96560-5c99-4e29-ad3e-b66fb7072549" />

<img width="600" alt="Scherm­afbeelding 2025-06-13 om 08 10 11" src="https://github.com/user-attachments/assets/db6ef614-e3ab-4700-a1df-fb8705e8737b" />

<br>
<br>

**Detail page - overview**
This page consists of:
- breadcrumbs (for navigation)
- information & related relations
- basic information about the work of art : type, artist en date 
- article with more information about the artwork

<img width="500" alt="Scherm­afbeelding 2025-06-13 om 08 17 28" src="https://github.com/user-attachments/assets/306e2b17-eaca-41e3-ab7b-bb99ea747b55" />

<img width="500" alt="Scherm­afbeelding 2025-06-13 om 08 17 45" src="https://github.com/user-attachments/assets/c3a1fbe3-508a-42fe-b723-1930f6f26972" />

<img width="500" alt="Scherm­afbeelding 2025-06-13 om 08 22 52" src="https://github.com/user-attachments/assets/d28cb795-7553-4a17-8a8d-c3d9a02e7598" />

<br>
<br>

**Detail page - persons**
This page is almost the same as the previous detail page. The only difference is the personal link to the artists website, the year of their work was presented and information about the artits! 

<img width="1482" alt="Scherm­afbeelding 2025-06-13 om 08 23 28" src="https://github.com/user-attachments/assets/1f2ae399-5c91-43da-9f8f-59b7730cd5cd" />

<img width="500" alt="Scherm­afbeelding 2025-06-13 om 08 25 54" src="https://github.com/user-attachments/assets/5b83dd7c-ea1b-4833-9edd-f08e14aaaeb9" />


<br>
<br>

**Archive page - grid & list**
This page consists of all the information basic information giving in a lay-out purposely made for searching in data. There is also a grid view, which shows images in a grid. The user has a option to search in only images and in only data! Just like the detail page, the archive page also has breadcrumbs for navigation!

<img width="500" alt="Scherm­afbeelding 2025-06-13 om 08 32 19" src="https://github.com/user-attachments/assets/8a578644-d7ff-417b-99db-c3e8dabcce8f" />

<img width="500" alt="Scherm­afbeelding 2025-06-13 om 08 32 34" src="https://github.com/user-attachments/assets/5aed646e-1103-4736-8781-ff10d068070f" />

<br>
<br>


**Navigation**

<img width="300" alt="Scherm­afbeelding 2025-06-13 om 08 33 42" src="https://github.com/user-attachments/assets/4a7da7ae-2d33-4019-9434-4e200c8917b6" />

<img width="200" alt="Scherm­afbeelding 2025-06-13 om 08 33 56" src="https://github.com/user-attachments/assets/dd20df48-edd3-4a6b-a757-eb1617c0546c" />

<img width="400" alt="Scherm­afbeelding 2025-06-13 om 08 34 06" src="https://github.com/user-attachments/assets/1d332840-27da-4bb0-aa04-ad7aa3167943" />

<img width="300" alt="Scherm­afbeelding 2025-06-13 om 08 34 23" src="https://github.com/user-attachments/assets/4e4e5ac7-0f32-4b11-b024-9296d8152a61" />

## YUFACS Website Version 1

YUFACS refers to the Yale Undergraduate Fiber Arts and Crafting Society, an undergraduate student organization at Yale University meant to be a chill place for students to gather and work on fiber arts projects together. The organization is just a few years old, and we are creating a website to help formalize it, show off our work, and provide resources for members/interested students. This will be the MVP of the website, with the simplest, most important pages.

### Club Background

Next year (Fall 2026), the club will have the following leadership:
- Octavio Balbarin (Trumbull '28, Chemical Engineering) . President
- Ryan Fernandes (Trumbull '28, Electrical Engineering and Computer Science) . President
- Grace May (Trumbull '28, Political Science and Linguistics) . Treasurer

The club will revolve around weekly craft nights, possibly with themes for different movies, holidays, etc. The craft nights will normally be "bring your own craft," with some side groups for beginners or specific lessons. We also hope to host masterclasses with pro knitters and crocheters in the New Haven community, as well as organize community service efforts to knit clothes and gifts for those in need.

### Pages

The MVP of the website should have the following pages:

1. Home
- The home page should have an auto-rotating hero image gallery with dots to indicate what image the gallery is on. This should have the name of the club, with the nav bar above. The nav bar should have the logo of the club (goes to home page/reloads) on the left and the pages on the right. Below the hero image, there should be some simple information about the club in a gallery format, buttons/links to other pages, and a section with contact information/links to social media. The footer should have space for links that we designate, as well as "2026 Yale Undergraduate Fiber Arts and Crafting Society".

2. About Us
- The about us page should be a simple pages with text and images to explain what the club is, who the leadership is, etc. There should be space for text along with photos and a bubble section for the three leaders

3. Events
- The events page should have cards (that expand into modals) for both upcoming and past events. It should allow you to export the events to your Google Calendar, which in reality will just be an invite link to a shared Google Calendar for the club. For now, make the events static, not being sourced from the shared calendar

4. Join
- This should just link to a google form that we put in the data.ts file of the website

5. Gallery
- This should be a gallery of images of projects. When you hover over an image, it should show you some information (title, creator date). If you click on a project, it should open up a modal with more information and allow you to click left and right to see more projects

### Architecture

Set this up as a Next.js project with typescript and tailwindcss. Use data.ts for all static data and create datatypes for all data objects to be used in the site. Make it clear where images should go and have a well-organized folder/naming structure. For now, the project should be fully static and have no backend.

### Mobile Compatibility

Make sure that all pages, buttons, interactions, etc are mobile friendly, and that they handle page resizing gracefully. Namely, the navbar menu should convert to a sidebar or dropdown when on smaller screens, as needed.

### Content

All images to be used in the first version of the website are in /content_images. All descriptions are in /content_descriptions. All styling references are in /styling_content
Laundry Service Website
CSS Learning Project README

STUDENT: Meshach
TASK: CSS Layout using Float, Clear, Overflow, Display, Position

WHAT I BUILT

A Navigation Bar with Logo, Links, and a Username button
A Hero Section with heading text on the left and an image on the right
A Book a Service call-to-action button

FILE STRUCTURE

project/
index.html - Main HTML file
newstyle.css - All CSS styles
washing-machine.png - Hero image
README.txt - This file

CSS CONCEPTS USED

1. FLOAT
float: left - Logo, Nav Links, Hero Text
float: right - Username Button, Hero Image
float: none - Default not floated

2. CLEAR
clear: both - .clear div after Hero Section

3. OVERFLOW
overflow: hidden - nav and .hero prevents height collapse

4. DISPLAY
display: inline - li items in navbar side by side
display: inline-block - Username button Book button

5. POSITION
position: absolute - ul to center nav links
left: 50% - Moves ul to center of page

HTML STRUCTURE

nav
.logo float left
ul position absolute centered
Home Services About Us Contact Us
.btn float right

section.hero
.hero-text float left
h1 heading
p description
.hero-btn
.hero-image float right
.clear clear both

KEY LESSONS LEARNED

DOUBT 1: Username button was not on the same line as Logo and Links
FIX: Added float left to ul so it shrinks to content width
REASON: ul is a block element by default it takes full width
float left makes it shrink and sit beside the Logo

DOUBT 2: text-align center was not centering the nav links
FIX: Used position absolute and left 50% on the ul
REASON: text-align center only centers text inside an element
It does not move the element to the center of the page

DOUBT 3: nav was collapsing when children were floated
FIX: Added overflow hidden to nav
REASON: Floated children are removed from normal flow
overflow hidden forces the parent to wrap around them

HOW TO RUN

1. Open the project folder
2. Make sure all files are in the same folder
3. Open index.html in browser or use Live Server in VS Code
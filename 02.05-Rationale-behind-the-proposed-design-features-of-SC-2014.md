SuttaCentral is designed with simplicity and beauty in mind; information that the user is looking for should be readily available and easy to find. But we remember that we are dealing with sacred texts, so things should be beautiful to look at, and should communicate the sense of authority, balance, and calm that characterize the Dhamma.

The navigation is designed to get the user to the place they want to go as quickly as possible. Once they are at a text page, all distraction is removed, and there is just the text itself. Everything else -- textual information and the like -- is quietly put away, but accessible at an instant.

The proposed redesign aims to enhance these core principles of SuttaCentral, with a special focus on making the site work seamlessly across the extensive range of devices used today, from large screen PCs, even TVs on the wall, to tablets and even tiny mobile screens.

## Problems with the 2013 design

While the 2013 redesign of SuttaCentral took the variety of screens into account, it is not optimal on smaller screens, and can be improved across the board. Some problems include:

* **The sidebar** has become cluttered and ugly, with navigation buttons, scroll bars, and different sized text areas. While individual issues can be addressed, there is the more intractable problem that on small screens the sidebar forces its way into the main text. In addition to its aesthetic limitations, it is only accessible at the top of the page; if you're in the middle of a long text you can't use it without scrolling back to the top.

* **The header** elements such as menu and search are small and hard to use on mobile devices. The menu, also, is a traditional drop-down form that is okay on a desktop, but difficult on a mobile or tablet.

* **The tables**, including the division/subdivision view and details pages, are almost illegible on small screens.

* **The future** will see SC adopt more tools and capabilities, and there needs to be room to allow this growth.

## The fix

Rather than address these issues piecemeal, we have gone back to the drawing board and re-imagined how each of these elements should work best, using the possibilities of modern web technologies, and drawing on our growing familiarity with what works and what doesn't work on mobile and touch screens.

* **The sidebar** has been completely rebuilt. We started by looking at how various apps that handle complex documents present their Tables of Contents and similar. Across such things as pdf readers, ebook readers, word processors, default Android apps, even file browsers, there are two consistent features in how such things are presented:

 - They are in a pane on the left;
 - Their display is controlled by the user; usually off by default.

  We settled on a side tab, with fixed position so that it is always available even in long documents. This gives us the flexibility to include all that we need in a beautiful, intuitive, touch-friendly interface, and it allows us the flexibility to expand in the future. 

* **The header** is one of the hardest UI elements to get right. It has been made slimmer and simpler, but the active areas are larger. In fact almost all the header area is now taken up with three kinds of active fields: the main title, which, as before, takes you to the Home page; the menu; and the search. Each of these fields has been carefully optimized for display on any screen size.

  Rather than the old drop-down menu, we have implemented a large panel which gives access to the entire corpus at once. This panel will reflow to optimal form on any device. 

  Search is much the same, but simplified. We have removed the term "Search" from the field; search is one of the most ubiquitous technologies on the web, and most modern search engines (Google, Yahoo, Bing, Youtube, Facebook...) omit this, assuming no doubt that users know what to do. At narrow screen sizes the search field disappears leaving just the magnifying glass icon, as is standard on mobiles, to be revealed by a click or tap.

* **The tables** have not be subject to the same kind of complete redesign, but they have been tweaked in some respects (the cite button, for example, is now on the left, making it easier to reflow the page). More significant, they have been made adaptive for mobiles, with narrower padding and the removal at small sizes of the Vol/Page column. (This will still be available for mobile users if they view the page in landscape mode.) The "Identifier" has been renamed "ID", to save horizontal space.

* **The Home page** is almost incidentally made irrelevant by these changes, especially the menu. You get what is effectively the same as the Home page tables in the menu on every page. This frees up the Home page for whatever we want. For now, we supply basic information there. In the future, I imagine we could use this for displaying the languages to be selected for our international version; or possibly something like a "Sutta of the day" or the like.



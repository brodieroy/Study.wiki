#JQ Mobile Buttons

#1 jQuery Mobile Pages    
##<div data-role="page" id="pagetwo">

###The data-role="page" is the page displayed in the browser
###The data-role="header" creates a toolbar at the top of the page (often used for title or search buttons)
###The data-role="main" defines the content of the page, like text, images, buttons, forms, etc.
###The "ui-content" class adds extra padding and margin inside the page content
###The data-role="footer" creates a toolbar at the bottom of the page
###Inside these containers, you can add any HTML elements - paragraphs, images, headings, lists, etc.

#2 jQuery Mobile Transitions
<a href="#pagetwo" data-transition="slide" data-direction="reverse">Slide</a>


#3 jQuery Mobile Buttons
<input type="button" value="Button">
<button class="ui-btn">Button</button>
<a href="#anylink" class="ui-btn">Button</a>

##We recommend that you use the <a> element with class="ui-btn" to link between pages, and <input> or <button> elements for form submission. 

#4 jQuery Mobile Button Icons
<a href="#anylink" class="ui-btn ui-icon-search ui-btn-icon-left">Search</a>

#5 jQuery Mobile Popups

data-position-to="window"	Popup will appear centered within the window
data-position-to="#myId"	Popup is positioned over the element with a specified #id
data-position-to="origin"	Default. Popup is positioned directly over the clicked element

<a href="#myPopup" data-rel="popup" class="ui-btn ui-btn-inline ui-corner-all">Show Popup</a>

<div data-role="popup" id="myPopup">
  <p>This is a simple popup.</p>
</div>
<----dis 뭐시기 까지 했음.
#6jQuery Mobile Toolbars





# People Feature User Stories

### Terminology
- autoprosopography - a collection of descriptions concerning one's social and family connections; here, a personal relationship manager.
- connection - a person with whom I have a social link
- dossier - collection consisting of information and entries concerning a connection
- entry - an entry associated with a connection, located within connection's dossier

## Authentication

As a user,
- when I visit the sign-up page, to start my autoprosopography, I should be able to 
> - register with
> > - an email,
> > - a username,
> > - my first name,
> > - my last name (if I so choose),
> > - a password.
> - I should receive an error message if
> > - any field is too long or short;
> > - my email is
> > > - already in use, or
> > > - if I did not enter a valid email address;
> > - my password and confirm password inputs do not match.
- when I visit the login page, to access my autoprosopography, I should be able to
> - enter my email and password, then
> > - be redirected to the application, or
> > - receive an error message if
> > > - I entered a username/email that is not registered,
> > > - the username/email and password combination is incorrect.
- to close access to my autoprosopography and secure my information, I should be able to 
> - log out from the dashboard, and
> - be redirected to the home page to know that I am no longer logged in.


## People - Feature 1 (CRUD)

As an auto-prosopographer, to manage dossiers for my social connections,
- when I press the Dossiers header on the left menu, the right panel should serve me an input form to CREATE and fill in the information for my connection. 
- when I select a dossier from the left menu, the right panel should serve me their information, to be READ and UPDATED.
- when I no longer find the connection’s information useful, I should be able to DELETE it, along with its associated information.

## Entries - Feature 2 (CRUD)

As an auto-prosopographer, to manage notes about my connections, when a dossier is selected from the left menu, and 
- I press the Entries header in the middle menu, the right panel should serve me a form to CREATE an entry.
- I select an entry from the middle menu, 
> - the right panel should serve me a form to READ and UPDATE an entry, and
> - include a button to DELETE the entry.

## Tags - Feature 3 (CRD) - Bonus
As an auto-prosopographer, to organize my dossiers,
- when I am on the main screen, accessed by pressing the Prosopeople or Dossiers header, or the logos, I can 
> - select tags to filter the dossiers that appear on the left menu,
> - add new tags, and
> - delete a tag, which also dissociates it from every dossier.
- When I have selected a dossier from the left menu, I can
> - press the Tag icon on the dossier's Description view to view the person's tags, and also
> - select existing tags with which to associate the dossier by searching in the middle menu's search bar, and
> - dissociate tags from the dossier.


## Image Gallery for Entries - Feature 4 (CRD) - Bonus
As an auto-prosopographer, to add additional detail to my entries,
- when I am on the edit-entry form, accessed by selecting a dossier, and selecting a new entry or editing an existing entry, I can 
> - upload a new image,
> - press an arrow button to slide the reel to see other uploaded images,
> - press on an image to see it in an enlarged view, and
> - delete images by pressing on the delete button.
- When I am on the enlarged image view, I can
> - press escape, or click outside the image to return to the edit-entry form.

## Features to Come:
- Mobile Optimization
- iOS version
- Events


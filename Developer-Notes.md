> What you read here may be impossible to decipher, incomplete, inaccurate, out-of-date. Yet, you may still find it helpful in your pursuits.

Hello,

If you are reading this, I am dead... jk. 

If you are reading this, I sincerely appreciate your drive to learn something in pursuit of gaining more control over your home. I am leaving this page of notes so that others can learn from my discoveries, or finish what I start if they so desire. What you'll find on this page is to be considered...

# ☠️  _**DANGEROUS CONTENT**_ ☠️ 
---
This project is forked from some other repo as a template. I hastily added a testing framework. There may be excess libraries. If you delete `yarn.lock` the build breaks. IDFK. 

LitElement is a weird library that I know nothing about. Rendering events sucks.

**Rant Over?**

## Basic Structure (Latest)

1. Entry JS File
    1. Linked Lovelace Template Card
        1. Get `customCards` attribute from global `window`, add object to array so Linked Lovelace Template Card is available in UI options
        2. Declare `customElement` `LitElement` class extensions
            1. Declare Editor Visual UI Card/JS
                1. Look up available templates, use as buttons in the Editor UI that autofill `template` and `ll_data`
            2. Everything else in here is amateur trash, literally just some garbage UI over a click handler that triggers everything.
                1. Initialize Home Assistant Controller (WebSocket Management)
                    1. Initialize Linked Lovelace Controller
                        1. Initialize Dashboard Controller, View Controller, Template Controller
                2. Await Refresh of Data from HASS Controller
                    1. Initialize new Linked Lovelace Controller
                    2. Get All Dashboards (no config) from HASSIO via WebSockets
                    3. For each Dashboard, get the config and register in Dashboard Controller using Dashboard and DashboardConfig
                        1. Gets all of the templates and views in a Dashboard/Config
                        2. Add each view to the View Controller
                        3. Render each template against existing set of templates and add result to Template Controller
                3. Trigger `updateAll` function of HASS Controller
                    1. Take All Dashboards in Dashboard Controller and process each card in all views for every dashboard through Template Controller renderer
                    2. Take processed result, and pass each updated dashboard config to HASS WebSocket Controller 
                4. Repaint card

## WIP Guides(?)

### First Time User Guide
1. Create a new UI Dashboard (for now)
2. Go to that UI Dashboard
3. Edit the raw config, and add `template: true` to it. Save.
4. Create a View in this new UI Dashboard. The `url-path` of the view will become the ID of the template.
5. Create **exactly one card** in the newly created view
    1. Otherwise, **your template will be _ignored_**
6. Navigate to an existing User-Created Dashboard
    1. Dashboards created by Home Assistant cannot be managed, see Default Dashboard if needed
7. Add a card of type `custom:linked-lovelace-template`, or select it from the Cards UI, or add `template: VIEW_URL_PATH` to the top level of any card in any view.
8. Trigger an update by clicking "Update All" on any `custom:linked-lovelace-template`. 
    1. **ONLY SAVED CHANGES WILL BE UPDATED. IF YOU CLICK THIS IN THE EDITOR, THE ACTIVE CHANGES WILL NOT BE INCLUDED**
9. Refresh the page
10. Voila
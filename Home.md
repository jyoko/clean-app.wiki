##Warning: HEAVY REWRITE NOT ONLINE

Found myself spending a lot of time hacking concepts for dynamic updating and rendering into my web framework, decided to quit attacking it piecemeal and change platforms. I'm rewriting appIzer as a complex React component and migrating to a proper Javascript development stack... The PITA factor for how bad these new technologies are documented for a new user is offset by how much less code I actually have to write.

As long as I can keep the hours in this might be a solid project by Jan 20.

Lots of new code, design rules, and documentation coming by this weekend.

Welcome to the wiki. Dumping info here for now:

###branch structure

I'm intentionally working towards a branch structure like this:


               ---stable--->appIzer versioning begins
              /
             /
    --main-->Example here
      \      \
       \      \
        \      -----dev---->working from here
         \
          \
        appIzer------------>clean-app will spinoff into this

###appIzer

appIzer will be an easy-to-use (library|utility) that simplifies building a multi-device, multi-purpose, web-based application. In its current stage it's basically an extension of jQueryUI and may end up getting properly built that way. The idea is you create or copy a form into appIzer, it automatically applies styles and logic for different devices, and allow 'plugins' to the display that will let you extend the simple form functionality once with different behavior in different displays (eg: plot addresses on a map below the listing editor on a large screen, on a swipeable sidebar for small-screens, display/edit on the map on a tablet/mid-size screen; arrival/departure alerts; etc).

This is the more interesting software aspect I decided to develop when I realized how few -- or *bad* -- the options are for building a general purpose web app supporting different displays. I want to enable small businesses to progress from lots of hard copy reconciliation or data entry to automatic tracking and updates using the tools they already have. Since nearly all businesses will already have Internet connections and PCs/smartphones/tablets -- and appIzer is meant to be used in all HTML5 compatible environments -- if there's a hacker on staff they don't need to spend any money to get enterprise-level utility.

That's the idea, anyway. Attaching it to the right backend with smart analysis tools is on the backburner right now...
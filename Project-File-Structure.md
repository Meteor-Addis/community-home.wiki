## Meteor Conventions
The Meteor app structure (by convention) follows the structure (moved from the README file) below:

```
.
├── client ..................................................// All client code
│   │── main.html ...........................................// Bare minimum page markup
│   │── main.js   ...........................................// Mostly shared template functionality
│   ├── css .................................................// CSS or Less files
│   │   └── style.css
│   ├── lib ..................................................// external JS library files, included/run before all client code
│   │   └── skrollr/skrollr.min.css
│   └── templates ............................................// All template files
│       ├── includes  ........................................// Fragments of a page layout
│       │   ├── footer.html
│       │   └── navigation.html
│       ├── layout  ..........................................// Main page layout
│       │   └── layout.html
│       └── views ............................................// Templates for pages or components
│           ├── auth
│           │   ├── login.js
│           │   └── login.html
│           ├── blogs
│           │   ├── blogs.html
│           │   └── blogs.js
│           ├── events
│           │   ├── event_detail.html
│           │   ├── events.html
│           │   └── events.js
│           ├── home
│           │   ├── index.html
│           │   └── index.js
│           ├── members
│           │   ├── members.html
│           │   └── members.js
│           ├── topics
│           │   ├── topics.html
│           │   └── topics.js
│           └── userprofiles
│               ├── userprofiles.html
│               └── profiles.js
├── lib ......................................................// Shared between client and server, runs first
│   ├── collections.js
│   ├── permissions.js
│   └── router.js
├── LICENSE
├── public ....................................................// Static content to be shared publicly
│   └── images
│  
├── README.md
└── server ....................................................// All Server Code
│    ├── lib  .................................................// server library files, also runs before all server code
│        └── settings.js
│        └── sample/sample.js
│    ├── methods       ........................................// Meteor server methods for each collection
│        └── events.js
│        └── blogs.js
│        └── topics.js
│    ├── publications  ........................................// Meteor server publications for each collection
│        └── events.js
│        └── blogs.js
│        └── topics.js
│    ├── accounts      ..........................................// Server code related to accounts
│        └── hooks.js
│        └── validation.js
│        └── status.js
    └── main.js   ...............................................// Entry server code, shared
```

A clear file structure helps when working on a shared project such as ours and is very important to have clean maintainable code. 

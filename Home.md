## CiviMobile GSOC 2016 Project
I am working on CiviMobile this summer as my GSOC project. You can view my proposal here: <https://summerofcode.withgoogle.com/projects/#4960791954456576>

### Project log

**01/07:** After analysing the current implementation and researching Civi and its api, to date I have created the structure and design of the site in Angular, with placeholders. I have replicated contact and event functionality from the old implementation to the extent that the site loads lists of contacts and events, which are searchable, and preserves state when moving around the view hierarchy. In working to implement the individual contact view, I've discovered that the current site is just loading and splicing html of the contact view from the main Civi install instead of loading the contacts and profiles direct from the api, which seems unnecessary to me. I'm currently working on doing the latter instead.
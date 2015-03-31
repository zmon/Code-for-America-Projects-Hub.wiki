Projects Hub is a singe page web app. Fragments of HTML is pulled in Javascript (Angular) views. 
This page describes views and fragments nesting.

Visually there three layouts: 
- Projects Hub (filtered and sorted card view of projects and ideas)
- Project Page (details of project definition and progress)
- Idea page (details of ideas for project, the same layout as Project Page with minor modifications)

All layouts are styled by CSS loaded in the main container: index.html. Some HTML fragments are reused among the three layouts. To help with targeting styling in different layouts each is wrapped in a div with unique class: .OK-hub-wrapper for Projects Hub, or OK-project-page-wrapper for Project Page and for Idea Page.

    [index.html] -- main container (has links to CSS, and loads Javascript)

    pages/[hub.htm] -- main container for Projects Hub fragments (has div.OK-hub-wrapper) 


    pages/[project.htm] -- main container for Project Card [?], Project Page and Idea Page (has div.OK-project-page-wrapper)
          contains: 
                    project/header.html
                    projecttype
                    static/cfahub.html

    map/[Filter.html] -- filters panel in the hub
    map/[Sort.html] -- filter results and sort projects control in the hub

    project/[contributers.html] -- <section> list of contributors to the project
    project/[description.html] -- <section> project title, subtitle, civic category, user goals description, link to project page 
    project/[development.html] -- <div row> [project progress HTML] + [JS insert of views/project/issues.html -- issues on GitHub]  + [{{card.techstack}} -- code stack from GitHub]  -- used in project page layout
    project/header.html -- <header> Project and Idea pages header 
    project/idea.html -- <div><div row>[{{card.suggester}}] + <article>[views/project/info.html]
    project/info.html -- <div row> -- project definition panels -- used in project/idea.html
    project/issues.html -- <p>list of project issues on GitHub -- used in development.html  
    project/preview.html -- <section> -- project image, developed in {{card.city}}
    project/project.html (not to be confused with pages/[project.htm]) -- <article> all project page content except header and footer
    project/socialbadges.html -- <div container-fluid><div row><section> -- project badges used in both project page (esp. this markup), and project card
    project/techandhelp.html -- <section>[{{card.platform}}] + [{{card.active}} -- needs JS to link to online product, if any] + [{{card.techstack}}] + [views/project/issues.html] -- used in project card in the hub

    static/cfahub.html -- <div> footer -- used in project page
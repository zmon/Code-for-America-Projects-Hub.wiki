Projects Hub is a singe page web app. Fragments of HTML is pulled in Javascript (Angular) views. 
This page describes views and fragments nesting.

Visually there three layouts: 
- Projects Hub (filtered and sorted card view of projects and ideas)
- Project Page (details of project definition and progress)
- Idea page (details of ideas for project, the same layout as Project Page with minor modifications)

All layouts are styled by CSS loaded in the main container: index.html. Some HTML fragments are reused among the three layouts. To help with targeting styling in different layouts each is wrapped in a div with unique class: .OK-hub-wrapper for Projects Hub, or OK-project-page-wrapper for Project Page and for Idea Page.

    [index.html] -- main container (has links to CSS for all fragments, and Javascript call)

    pages/[hub.htm] -- main container for Projects Hub fragments (has div.OK-hub-wrapper) 


    pages/[project.htm] -- main container for Project Card [?], Project Page and Idea Page (has div.OK-project-page-wrapper)
          contains: 
                    project/header.html
                    projecttype
                    static/cfahub.html

    map/[Filter.html] -- filters panel in the hub
    map/[Sort.html] -- filter results and sort projects control in the hub

    project/[contributers.html] -- list of contributors to the project
    project/[description.html] -- project title, subtitle,  
    project/
    project/
    project/
    project/
    project/  
